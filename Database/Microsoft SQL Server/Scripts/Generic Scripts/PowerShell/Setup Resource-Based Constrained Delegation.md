# SQL Server Kerberos SPN Registration and Resource-Based Constrained Self-Delegation

**Document type:** Technical procedure  
**Applies to:** Active Directory, Windows Server, Microsoft SQL Server  
**Revision:** 1.6  
**Last updated:** 2026-11-04  
**Example host:** `DRASSQL2022`  
**Example SQL Server service account:** `NDTG\DatabaseUser` (account name: `DatabaseUser`)

## Revision log

| Revision | Date | Description |
| --- | --- | --- |
| 1.0 | 2026-10-21 | Initial RBCD procedure. |
| 1.1 | 2026-11-04 | Document service-account self-delegation, SPN ownership, verification, and rollback. |
| 1.2 | 2026-11-04 | Focus exclusively on Windows-authenticated SQL Server linked-server connections; remove unrelated delegation scenarios and add end-to-end identity verification. |
| 1.3 | 2026-11-04 | Clarify IT Helpdesk / Active Directory administrator assistance and permissions required for AD inspection, SPN registration, and delegation changes. |
| 1.4 | 2026-11-04 | Document original `Set-ADComputer` command, explain its distinction from `Set-ADUser`, and add verification for both resource-account configurations. |
| 1.5 | 2026-11-04 | Make destination SQL SPN ownership the mandatory RBCD resource-account selection rule; clarify source principal, preservation of existing permissions, and verification. |
| 1.6 | 2026-11-04 | Explicitly identify `DRASSQL2022` as the example SQL Server host and `NDTG\DatabaseUser` (`DatabaseUser`) as the example SQL Server service account throughout the procedure; clarify replacement of example values. |

## Signatures

| Role | Name | Signature | Date |
| --- | --- | --- | --- |
| Database Administrator | | | |
| Infrastructure / Active Directory Administrator | | | |
| Change Approver | | | |

## 1. Purpose

Document the SQL Server service-account **resource-based constrained self-delegation** configuration intended to support Windows-authenticated users querying a remote SQL Server through a linked server while retaining their own Windows identity.

The intended authentication path is:

```text
Windows user (DOMAIN\User)
    | Windows Authentication / Kerberos
    v
SQL Server A (linked-server source)
    | Linked server configured to use the caller's security context
    | Kerberos delegation (second hop)
    v
SQL Server B (linked-server destination)
    | Authorization as the delegated Windows user
    v
Remote query
```

The example SQL Server service identity is `NDTG\DatabaseUser`. **Self-delegation applies when the relevant delegating and resource identities are that same service account** (for example, both SQL Server services run under that account). Confirm the actual service identities on *both* SQL Servers before applying this configuration. If the destination SQL Server runs under a different account, self-delegation on `NDTG\DatabaseUser` alone does not authorize delegation to that other account.

Registering SPNs enables Kerberos to identify SQL Server services. Configuring RBCD permits a service principal to act on behalf of users to the specified resource identity. **Neither step alone guarantees that linked-server delegation succeeds**; the linked-server security mapping, user/account restrictions, authentication path, and remote permissions must also be correct.

The supplied PowerShell excerpt documents SPN registration and the intention to grant self-delegation, but does not include evidence that the final AD change was executed or that a linked-server query succeeded. Record the executed commands and test evidence in the change record.

## 2. Scope and security requirements

- **In scope:** SQL Server-to-SQL Server linked-server queries using Windows Authentication and the calling user's security context, where service-account self-delegation is the approved AD design.
- **Out of scope:** Delegation from separate web/application servers or other unrelated intermediary services.
- Confirm that both SQL Server Database Engine services run under the identity or identities expected by the approved Kerberos delegation design.
- The example ports `1433` and `50000` must be verified against actual SQL Server listener configurations; do not assume every instance uses the same service account.
- Register SPNs only against the AD identity that actually runs each SQL Server service. Check for existing/duplicate SPNs first.
- Do not enable unconstrained delegation. Preserve any previously approved RBCD entries and obtain AD/change approval before modifying permissions.
- Test with an actual remote Windows user and a linked-server query; checking an SPN or Kerberos ticket alone is insufficient.

## 3. Prerequisites

1. Active Directory PowerShell module (`Import-Module ActiveDirectory`) and appropriate AD permissions. **Contact IT Helpdesk or an Active Directory administrator if your account cannot run AD queries or modify AD objects.**
2. Verified SQL Server Database Engine service identities for each instance.
3. Verified TCP listening ports and client connection names (including aliases, if applicable).
4. Confirmation of the SQL Server A and SQL Server B service identities, and that self-delegation is appropriate for this specific linked-server path.
5. Baseline record of existing SPNs and RBCD permissions, and an approved rollback plan.
6. A Windows-authenticated remote client, a configured SQL Server linked server, and permission to test the remote login identity.

### IT Helpdesk / Active Directory administrator assistance

Some steps in this procedure may require **IT Helpdesk or an Active Directory administrator** to execute them, depending on your organization's delegated permissions and security policies. For example, `Get-ADUser` may be unavailable or blocked for your account or workstation, even though it is a read-only command. The Active Directory module must also be installed and accessible.

| Command or task | Typical access requirement | Who to contact if access is unavailable |
| --- | --- | --- |
| `Get-ADUser` / `Get-ADUser -Properties ...` | AD read access and the Active Directory PowerShell module; access may be restricted by organizational policy | IT Helpdesk / AD administrator |
| `setspn -L` / `setspn -Q` / `setspn -X` | Ability to query the relevant directory/SPN information | IT Helpdesk / AD administrator |
| `setspn -S` | Permission to register SPNs on the target AD service account | AD administrator or delegated identity administrator |
| `Set-ADUser` / `Set-ADComputer` / `Set-ADServiceAccount` for RBCD | Permission to change the destination SPN owner's RBCD security configuration; approved change | AD administrator or authorized delegated administrator |
| `Get-ADUser` to verify RBCD | AD read access to the relevant properties | IT Helpdesk / AD administrator |

**Recommended workflow:** The DBA confirms the SQL Server service identities, instance ports, and linked-server configuration; IT Helpdesk or the AD administrator runs any AD commands the DBA is not authorized to execute and returns the relevant output; the DBA then performs the remote Windows-authenticated linked-server test. Do not attempt to bypass AD access controls or assume that running PowerShell as a local administrator grants AD permissions. Record who performed the AD changes and retain the verification output in the change record.

Run on **each SQL Server host** to inspect the Database Engine service identities:

```powershell
Get-CimInstance Win32_Service |
    Where-Object { $_.Name -eq 'MSSQLSERVER' -or $_.Name -like 'MSSQL$*' } |
    Select-Object Name, StartName, State
```

## 4. Set the example values

**Example values only:** Throughout this procedure, `DRASSQL2022` is the example **SQL Server host** and `NDTG\DatabaseUser` is the example **SQL Server Database Engine service account** (`DatabaseUser` is its account name used in the AD examples). `NDT.GLOBAL` is the example DNS domain. Substitute the actual host, domain, service account, instance ports, and source/destination identities before running commands. The example host is not automatically both the linked-server source and destination.

```powershell
Import-Module ActiveDirectory

$Hostname     = 'DRASSQL2022'
$DomainFqdn   = 'NDT.GLOBAL'
$ServiceUser  = 'NDTG\DatabaseUser'  # Domain-qualified name for setspn
$ServiceSam   = 'DatabaseUser'       # sAMAccountName for Get-ADUser
$DefaultPort  = 1433
$NamedPort    = 50000
```

> This procedure consistently uses **`DRASSQL2022` as the example host** and **`NDTG\DatabaseUser` as the example SQL Server service account**. Verify the real server and account before applying it.

## 5. Review existing SPNs

```powershell
setspn -L $ServiceUser

setspn -Q "MSSQLSvc/${Hostname}.${DomainFqdn}:$DefaultPort"
setspn -Q "MSSQLSvc/${Hostname}:$DefaultPort"
setspn -Q "MSSQLSvc/${Hostname}.${DomainFqdn}:$NamedPort"
setspn -Q "MSSQLSvc/${Hostname}:$NamedPort"
```

Stop if an SPN is assigned to an unexpected account. Confirm which instance and account actually own each endpoint. Register only SPNs used by the SQL clients and appropriate for the protocol/connection format.

## 6. Register SQL Server SPNs

The `-S` option checks for duplicate SPNs before registration.

**Default instance (example TCP 1433):**

```powershell
setspn -S "MSSQLSvc/${Hostname}.${DomainFqdn}:$DefaultPort" $ServiceUser
setspn -S "MSSQLSvc/${Hostname}:$DefaultPort" $ServiceUser
```

**Named instance (example TCP 50000):**

```powershell
setspn -S "MSSQLSvc/${Hostname}.${DomainFqdn}:$NamedPort" $ServiceUser
setspn -S "MSSQLSvc/${Hostname}:$NamedPort" $ServiceUser
```

Run the named-instance commands only if the named instance actually listens on port `50000` and runs under the account identified by `$ServiceUser`.

Verify:

```powershell
setspn -L $ServiceUser
setspn -X
```

## 7. Configure resource-based constrained delegation for the linked-server destination

**Required rule:** Apply RBCD to the **Active Directory account that owns the destination SQL Server service SPN (`MSSQLSvc/...`)**. Set `PrincipalsAllowedToDelegateToAccount` on that **resource account**, authorizing the **actual source SQL Server service account**. Do not choose `Set-ADComputer` simply because SQL Server is installed on that host. Confirm the destination host, instance, port, connection name, and SPN used by the linked-server connection before proceeding.

The SPN owner and the allowed delegating principal have different roles:

| Role | How to identify it | Example when both SQL instances use one service account |
| --- | --- | --- |
| **Resource (destination)** | AD account owning SQL Server B's `MSSQLSvc/...` SPN | `NDTG\DatabaseUser` |
| **Allowed delegating principal (source)** | AD account running SQL Server A's Database Engine | `NDTG\DatabaseUser` |

If both identities are `NDTG\DatabaseUser`, the configuration is **service-account self-delegation**. If the source and destination accounts differ, authorize the source account on the destination SPN owner's AD object; that is **not** self-delegation.

### 7.1 Identify the destination SPN owner (mandatory)

Run the following for the **actual SQL Server B endpoint**, replacing the host and port as needed:

```powershell
$DestinationHost = 'DRASSQL2022'
$DestinationFqdn = 'DRASSQL2022.NDT.GLOBAL'
$DestinationPort = 1433

setspn -Q "MSSQLSvc/${DestinationFqdn}:$DestinationPort"
setspn -Q "MSSQLSvc/${DestinationHost}:$DestinationPort"
```

Check the returned AD distinguished name, not just the SPN text:

- `CN=DatabaseUser,...` means the resource is a **domain user account**: use **`Set-ADUser`** (section 7.2).
- `CN=DRASSQL2022,...` identifying the computer object means the resource is a **computer account**: use **`Set-ADComputer`** (section 7.3).
- A **group managed service account (gMSA)** requires **`Set-ADServiceAccount`** on the destination gMSA object, with the source principal authorized.
- If no SPN is found, or ownership is ambiguous or unexpected, **stop** and resolve the SPN registration/connection-name issue before changing RBCD. Do not infer ownership from the machine name.

Also confirm the **source** SQL Server Database Engine service identity, for example by running the service inspection command in section 3 on SQL Server A. Ask IT Helpdesk / the AD administrator to confirm the corresponding AD object.

### 7.2 Destination SPN owned by a domain user — recommended for the supplied example

**Use this path when the destination SPN lookup returns `CN=DatabaseUser,...` and the account is `NDTG\DatabaseUser`.** The following example assumes SQL Server A **also** runs under `NDTG\DatabaseUser`:

```powershell
Import-Module ActiveDirectory

# Destination SQL SPN owner (resource account).
$DestinationAccount = Get-ADUser -Identity 'DatabaseUser' `
    -Properties PrincipalsAllowedToDelegateToAccount

# SQL Server A service identity (allowed delegating principal).
$SourceAccount = Get-ADUser -Identity 'DatabaseUser'

# Review existing permissions BEFORE making any change.
$DestinationAccount | Select-Object SamAccountName, PrincipalsAllowedToDelegateToAccount

# CHANGE STEP: Execute only after AD review/approval and preservation
# of any previously authorized principals.
Set-ADUser -Identity $DestinationAccount.DistinguishedName `
    -PrincipalsAllowedToDelegateToAccount $SourceAccount
```

**If SQL Server A uses a different account**, replace `$SourceAccount` with that actual source service identity. Do not automatically use the destination account as both identities. **Do not run the setter unchanged if other approved principals already exist**; the AD administrator must preserve the required allow list when applying the change.

### 7.3 Destination SPN owned by a computer account — conditional alternative

Use this **only when the destination SQL Server SPN actually belongs to `DRASSQL2022$`** (or another verified destination computer account):

```powershell
$DestinationComputer = Get-ADComputer -Identity 'DRASSQL2022' `
    -Properties PrincipalsAllowedToDelegateToAccount

# Replace with the actual source SQL Server service identity.
$SourceAccount = Get-ADUser -Identity 'DatabaseUser'

$DestinationComputer | Select-Object Name, PrincipalsAllowedToDelegateToAccount

# CHANGE STEP: Only after AD approval and preserving existing principals.
Set-ADComputer -Identity $DestinationComputer.DistinguishedName `
    -PrincipalsAllowedToDelegateToAccount $SourceAccount
```

### 7.4 Permissions and change safety

`Get-ADUser` and `Get-ADComputer` are normally read-only, but organizational policy or module availability may require **IT Helpdesk or an AD administrator**. `Set-ADUser`, `Set-ADComputer`, `Set-ADServiceAccount`, and SPN registration require appropriate delegated AD permissions and change approval.

**Before changing RBCD**, record the existing `PrincipalsAllowedToDelegateToAccount` values on the **destination SPN owner's account**. Setting this property may replace existing allowed principals. Have the AD administrator preserve other approved entries and document the exact before/after values for rollback. Do not apply both user- and computer-account setters by default, and do not enable unconstrained delegation.

## 8. Verify Active Directory delegation and SPN ownership

Ask IT Helpdesk / the AD administrator to execute these commands if your account lacks the required access:

```powershell
# Use the actual linked-server destination host and port.
setspn -Q MSSQLSvc/DRASSQL2022.NDT.GLOBAL:1433

# If the destination SPN belongs to the domain user:
Get-ADUser -Identity 'DatabaseUser' `
    -Properties PrincipalsAllowedToDelegateToAccount |
    Select-Object SamAccountName, PrincipalsAllowedToDelegateToAccount

# Only if the destination SPN belongs to the computer account:
Get-ADComputer -Identity 'DRASSQL2022' `
    -Properties PrincipalsAllowedToDelegateToAccount |
    Select-Object Name, PrincipalsAllowedToDelegateToAccount
```

Verify that (1) the **destination SPN owner** is the account on which RBCD was set, (2) the **source SQL Server service account** is among the allowed principals, and (3) no existing approved principals were unintentionally removed. AD property verification alone does **not** prove the user's Windows identity was delegated; perform the linked-server tests in section 9.

## 9. Configure and test the Windows-authenticated linked-server path

### 9.1 Confirm the linked-server security mapping

On **SQL Server A**, inspect the linked-server configuration and its security mappings in SSMS under **Server Objects > Linked Servers > [linked server] > Properties > Security**.

For the intended Windows delegation scenario, the applicable login mapping must use **“Be made using the login's current security context”** (or the equivalent `sp_addlinkedsrvlogin` mapping with `@useself = 'True'`). A mapping that supplies a fixed remote SQL login does **not** prove Windows user delegation.

Confirm that the Windows user has the necessary login and object permissions on **SQL Server B**. Do not replace the user's identity with a shared privileged login merely to make the test pass.

### 9.2 Confirm the first hop uses Kerberos

From a **remote workstation**, connect to SQL Server A using **Windows Authentication**, using the DNS name and port matching its registered SPN.

Run on that connection:

```sql
SELECT
    ORIGINAL_LOGIN() AS original_login,
    SUSER_SNAME() AS execution_login;

SELECT
    session_id,
    auth_scheme,
    net_transport,
    local_tcp_port
FROM sys.dm_exec_connections
WHERE session_id = @@SPID;
```

Expected: `original_login` identifies the Windows user and `auth_scheme` is `KERBEROS`. This verifies the *first hop only*.

### 9.3 Confirm the second hop preserves the Windows identity

On SQL Server A, execute a query through the configured linked server. Replace `LINKED_SQL_B` with the actual linked-server name:

```sql
SELECT *
FROM OPENQUERY([LINKED_SQL_B],
    'SELECT ORIGINAL_LOGIN() AS original_login,
            SUSER_SNAME() AS execution_login,
            SYSTEM_USER AS login_name');
```

The returned identity should be the **intended Windows user**, not `NDTG\DatabaseUser`, an anonymous identity, or a fixed SQL login. Note that `OPENQUERY` requires the linked server to support the query and that the remote provider may impose configuration requirements.

If permitted, separately verify the **second-hop session** on SQL Server B while the remote query is active using `sys.dm_exec_connections` joined to `sys.dm_exec_sessions` (requires appropriate permissions). Confirm that the linked-server connection uses Kerberos, not just the original workstation-to-SQL connection.

A successful query with the wrong identity does **not** meet the objective of this procedure. Record both hop authentication schemes, the remote identity, and the linked-server security mapping as test evidence.

### 9.4 Optional Kerberos ticket checks

For troubleshooting, inspect tickets on the appropriate client/service host with `klist`. A client ticket for SQL Server A does not prove SQL Server A successfully delegated the user's identity to SQL Server B.

### 9.5 Record acceptance evidence

Capture the Windows user, SQL Server A and B host/instance names, each Database Engine service account, SPN ownership, linked-server name and security mapping, first-hop Kerberos result, destination identity, second-hop authentication evidence (where available), result, and timestamp.

## 10. Troubleshooting

| Symptom | What to check |
| --- | --- |
| SPN registration fails | SPN already exists, wrong service account, or insufficient AD rights. |
| Connection uses NTLM | Incorrect/missing SPN, client name mismatch, wrong port, or connection not actually using Kerberos. |
| First hop uses Kerberos but linked-server query fails | Confirm linked-server `useself` mapping, second-hop SPN ownership, service identities on both servers, RBCD on the correct resource account, user delegation restrictions, and remote SQL permissions. |
| Linked-server query succeeds under a shared login | Check for a fixed remote login mapping; success does not demonstrate Windows identity delegation. |
| Delegation property not visible | Check the AD account that owns the destination `MSSQLSvc/...` SPN (`Get-ADUser`, `Get-ADComputer`, or `Get-ADServiceAccount`, as appropriate); allow for AD replication. |
| Existing delegation stops working | Check whether the new RBCD command replaced previously authorized principals. |

## 11. Rollback

**Before the change**, capture the original SPN list and RBCD configuration with the AD administrator. Roll back only the additions made by this change, and preserve unrelated approved settings.

To remove an SPN that this procedure added (after verifying ownership and impact):

```powershell
setspn -D "MSSQLSvc/${Hostname}.${DomainFqdn}:$DefaultPort" $ServiceUser
```

Repeat only for SPNs added by the change. Do not remove SPNs required by active SQL Server connections.

To undo an RBCD change made with **`Set-ADUser`, `Set-ADComputer`, or `Set-ADServiceAccount`**, restore the **recorded original allowed-principals configuration on the specific AD object that was changed** using an approved AD procedure. **Do not blindly clear the entire property** if other delegating principals were present. Clearing the property is appropriate only if the documented pre-change configuration was empty and removal has been approved.

## 12. References

- [Register a Service Principal Name for Kerberos Connections — SQL Server](https://learn.microsoft.com/en-us/sql/database-engine/configure-windows/register-a-service-principal-name-for-kerberos-connections)
- [Kerberos Constrained Delegation Overview — Windows Server](https://learn.microsoft.com/en-us/windows-server/security/kerberos/kerberos-constrained-delegation-overview)
- [setspn command](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/setspn)
- [Set-ADUser](https://learn.microsoft.com/en-us/powershell/module/activedirectory/set-aduser)
- [Set-ADComputer](https://learn.microsoft.com/en-us/powershell/module/activedirectory/set-adcomputer)
- [Get-ADComputer](https://learn.microsoft.com/en-us/powershell/module/activedirectory/get-adcomputer)
- [Get-ADUser](https://learn.microsoft.com/en-us/powershell/module/activedirectory/get-aduser)

## 13. Original implementation evidence to retain

The supplied commands register four SPNs for `DRASSQL2022` and `NDTG\DatabaseUser`, retrieve the service account with `Get-ADUser`, and specify **`Set-ADComputer -Identity $Hostname -PrincipalsAllowedToDelegateToAccount $ServiceAccount`**. This historical command targets the computer object, whereas the documented decision rule requires RBCD to be set on the **actual destination SQL SPN owner** (the user object if the SPN is registered to `DatabaseUser`). The supplied excerpt does not include execution output or proof of a successful two-hop authentication test. Attach the executed command transcript, the linked-server security mapping, and a successful two-hop Windows identity test to the change record before describing the change as verified complete.
