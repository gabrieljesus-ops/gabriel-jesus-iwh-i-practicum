# Integrating With HubSpot I: Foundations Practicum

This repository is for the Integrating With HubSpot I: Foundations practicum.

## Custom object list view

Custom object (Brand Projects) list view in my developer test account:

https://app.hubspot.com/contacts/52408549/objects/2-74148244/views/all/list

## Custom object

**Brand Projects** (`2-74148244`), associated with Contacts. Custom properties:

| Property | Internal name | Type |
|---|---|---|
| Name | `name` | string |
| Client | `client` | string |
| Service | `service` | string |

## Routes

| Method | Route | What it does |
|---|---|---|
| GET | `/` | Gets all Brand Project records and renders them in a table (`views/homepage.pug`) |
| GET | `/update-cobj` | Renders the form to create a new record (`views/updates.pug`) |
| POST | `/update-cobj` | Creates a new Brand Project record with the form data, then redirects to `/` |

## Running locally

1. `npm install`
2. Create a `.env` file in the project root with `PRIVATE_APP_ACCESS=<your access token>` (this file is git-ignored).
3. `node index.js` and open http://localhost:3000

**Note on the access token:** HubSpot no longer allows creating legacy private apps. As the replacement, I created a **service key** named "Gabriel's Practicum Private App" in the developer test account, with the `crm.schemas.custom`, `crm.objects.custom` and `crm.objects.contacts` read and write scopes.
