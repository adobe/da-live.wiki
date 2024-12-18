_**Note that this feature is currently under development and not yet released**_

Each folder and page in DA can have access control permissions. This allows an administrator to specify who can see pages and who can edit.

## Declaring ACLs

ACLs are declared on the owner organisation level configuration in a sheet called `permissions`.

<img width="1164" alt="Screenshot 2024-12-18 at 10 53 27" src="https://github.com/user-attachments/assets/a7c83571-d16e-4f01-93d1-083b118d2513" />

Permissions are defined on a per-path basis. Each path listed gives permissions to individual users or IMS groups. The following permissions can be given in the `actions` column:

* `read`: the user can read resources on the path
* `write`: the user can write resources on the path; `write` implies `read` permissions too
* ` ` (nothing): the user does not have any permission on the path

Users/groups are specified in the `groups` column. This is a comma-separated list of user emails and/or IMS Orgs/IMS group tuples. The IMS IDs can also be used instead of the descriptive name.

## Path syntax

The following path syntax is supported:

* `/project/dir/document1` - matches this specific document (`document1`) and nothing else. In the above screenshot `joe@bloggs.org` is given write access to the `/project2/newsite/docs/factsheet` document
* `/project/dir/subdir1` - matches this specific folder (`subdir1`) and nothing else
* `/project/dir/*` - matches all documents and folders _**under**_ `/project/dir` but does not match the `dir` folder itself. In the above screenshot 'joe@bloggs.org` is given read access to all documents and folders under /project2/newsite
* `/project/dir/+*` - matches all documents and folders under `/project/dir` including the `dir` folder itself. In the above screenshot users in the IMS group `IMS Org A/IMS Group` are given _no_ access to `/project2/newsite/notes` and its subfolders and documents.
