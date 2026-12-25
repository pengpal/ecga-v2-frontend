<div align="center">

<img src="icon.svg" alt="" width="112">

# E-CGA v2 frontend

A web app that helps nurses assess the health of older patients.

`Vue 2` `Vuex` `Vue Router` `Buefy` `Axios` `Docker`

[Backend](https://github.com/pengpal/ecga-v2-backend) · [Version 1](https://github.com/pengpal/ecga-frontend)

</div>

<img src="preview.png" alt="The dashboard in Thai: a list of made-up patients with the date of their last assessment" width="100%">

We rebuilt it in 2022 with a new dashboard, seven of the original assessments and a layout that works on iPad.

## Quick start

You need Node.js 16. Start the [backend](https://github.com/pengpal/ecga-v2-backend) on port 8080 first.

```sh
git clone https://github.com/pengpal/ecga-v2-frontend.git
cd ecga-v2-frontend
rm package-lock.json yarn.lock
npm install --legacy-peer-deps
npm run serve -- --port 3000
```

The lockfiles point to a package registry that no longer works, so remove them before installing.

## How it works

Nurses add patients on the dashboard, run the assessments and read every past result on one page. The seven assessments cover nutrition (MNA), oral health, fall risk, Timed Up and Go, eyesight, knee osteoarthritis and osteoporosis risk (OSTA).

As in version 1, the questions and scores come from one JSON file and each form works out its own result. What changed is around it:

| | Version 1 | Version 2 |
| --- | --- | --- |
| Assessments | 13 | 7 |
| How often | Once a year per patient | As many times as needed |
| Result pages | One per assessment | One page for all |
| Login | Token stored in MySQL | JWT |

The API and the old components use different field names, so small adapter functions in the store translate between them:

```js
const patientAdapter = original => ({
  ...original,
  hn: String(original.hn).padStart(6, '0'),
  first_name: original.firstName,
  last_name: original.lastName,
})
```

## Known issues

- The API address `http://localhost:8080` is written directly in `src/store/index.js`.
- `docker-compose.yaml` points to the backend image instead of this app.

## Team

[@pengpal](https://github.com/pengpal), [@pasaweez](https://github.com/pasaweez)

<br>

<a href="https://github.com/pengpal#gh-light-mode-only"><img src="https://raw.githubusercontent.com/pengpal/pengpal/main/art/headers/ecga-v2-frontend-light.svg" alt="Back to pengpal's profile"></a>
<a href="https://github.com/pengpal#gh-dark-mode-only"><img src="https://raw.githubusercontent.com/pengpal/pengpal/main/art/headers/ecga-v2-frontend-dark.svg" alt="Back to pengpal's profile"></a>
