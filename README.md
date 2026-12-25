# E-CGA v2 frontend

Web app nurses use to screen the health of older patients. This is the second version of [ecga-frontend](https://github.com/pengpal/ecga-frontend) from 2021, rebuilt in 2022 with a new dashboard, seven of the original assessments and a layout that works on iPad.

It needs [ecga-v2-backend](https://github.com/pengpal/ecga-v2-backend) to log in and save data.

## What it does

- Register and log in as a nurse
- Add, search, edit and delete patients from the dashboard
- Run seven assessments, as many times as needed
- Show a patient's results on one page

The assessments cover nutrition (MNA), oral health, fall risk, Timed Up and Go, eyesight, knee osteoarthritis and osteoporosis risk (OSTA). The interface is in Thai.

## Built with

Vue 2, Vuex, Vue Router, Buefy and Axios. A Dockerfile builds the app and serves it with nginx.

## Run it

Use Node 16. Start the backend on port 8080 first.

```sh
rm package-lock.json yarn.lock
npm install --legacy-peer-deps
npm run serve -- --port 3000
```

The lockfiles point to a package registry that no longer works, so remove them before installing.

## Known issues

- The API address `http://localhost:8080` is written directly in `src/store/index.js`.
- The Dockerfile uses the latest Node LTS, which is newer than the Node 16 this was tested on.
- `docker-compose.yaml` points to the backend image instead of this app.

## Team

[@pengpal](https://github.com/pengpal) and [@pasaweez](https://github.com/pasaweez)

<br>

<a href="https://github.com/pengpal#gh-light-mode-only"><img src="https://raw.githubusercontent.com/pengpal/pengpal/main/art/headers/ecga-v2-frontend-light.svg" alt="Back to pengpal's profile"></a>
<a href="https://github.com/pengpal#gh-dark-mode-only"><img src="https://raw.githubusercontent.com/pengpal/pengpal/main/art/headers/ecga-v2-frontend-dark.svg" alt="Back to pengpal's profile"></a>
