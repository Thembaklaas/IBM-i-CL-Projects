# SAVLICPGM_JOB

## Overview

`SAVLICPGM_JOB` is an IBM i CLLE program designed to process licensed programs from a DB2 table and interact with an operator before attempting to save each licensed program.

The project demonstrates:

- CLLE programming
- DB2/SQL interaction using `RUNSQL`
- Temporary work tables in `QTEMP`
- Database file overriding with `OVRDBF`
- Record processing with `DCLF` and `RCVF`
- Operator messaging using `SNDPGMMSG` and `RCVMSG`
- Message monitoring with `MONMSG`
- Timeout and error handling
- Failure logging to a DB2 table
- IFS/CSV reporting and email reporting (planned/remaining portion)

## Current status

**Work in Progress**

The source included in this repository is a partial working example based on the currently documented portion of the program. The original material supplied for this portfolio entry contains analysis of the program rather than the complete source member.

The remaining processing logic includes the operator response handling, `SAVLICPGM` execution, success/failure logging, CSV export, and email reporting.

## Processing flow

1. Clear previous failure records from `DENZO.FAILS`.
2. Create `QTEMP/LICWORK` from `DENZO.LICLIST`.
3. Override `LICWORK` to the QTEMP table.
4. Read licensed programs using `RCVF`.
5. Prompt the operator for a device name or `SKIP`.
6. Wait for an operator response.
7. Log timeout/error conditions and continue processing.
8. Continue with the save/reporting workflow.

## IBM i technologies demonstrated

- CLLE
- IBM i message handling
- DB2 for i
- `RUNSQL`
- `QTEMP`
- IFS
- IBM i operator message queues

## Important

Before publishing this project publicly, replace any real company names, library names, database objects, email addresses, usernames, system identifiers, or other proprietary information with generic examples.

