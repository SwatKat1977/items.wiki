# Getting Started

ITEMS (Integrated Test Management Suite) is a web-based test management tool
written in Python. It is made up of four small services that talk to each
other:

| Service | What it does | Default port |
|---|---|---|
| **Identity** | Users, roles, project membership, logins | 5050 |
| **CMS** | Content management: projects, folders, test cases, custom fields, case types | 6050 |
| **Gateway** | Single API entry point for the portal; proxies to Identity and CMS | 7050 |
| **Web Portal** | The browser user interface | 8000 |

## Which version should I use?

Use a [tagged release](https://github.com/SwatKat1977/items/releases) for
anything other than development. The `main` branch is the live development
branch and may contain unfinished features. The project is currently an
**Alpha** and is not production ready.

## Choose how to run it

- **Docker (easiest):** see [Running via Docker](Running-via-Docker).
- **From source (for development):** see [Building ITEMS from source](Building-ITEMS-from-source).

## First login

The Identity database is created with a default administrator account 'admin@localhost' with default password of 'item_admin_2025'
Create it with the Identity DB builder (see
[Building ITEMS from source](Building-ITEMS-from-source#create-the-databases))
and choose your own admin password, or ask it to generate a random one.
**Do not leave a default password in place.**

<!-- TODO(Paul): first-steps walkthrough: create a project, add a folder, add a test case. -->

## Where next

- [Roadmap](Roadmap)
- [Report a problem](https://github.com/SwatKat1977/items/issues)
- [Contributing](https://github.com/SwatKat1977/items/blob/main/CONTRIBUTING.md)
