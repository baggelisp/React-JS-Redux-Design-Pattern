# React + Redux design pattern

A small React app that shows how I structure Redux state: the store is set up with **Redux Toolkit**, each feature keeps its own reducer and API calls, and pages use React Router.

## Stack

React 17 · Redux Toolkit · React Redux · Redux Thunk · Redux Logger · React Router 6 · Axios

## How it is organised

```
src/
├── App.js            routes: Home and About
├── store.js          configureStore with one reducer per feature
├── features/
│   └── todo/         to-do reducer, Axios API calls and the to-do table
└── pages/            Home and About pages
```

The store is created once in `store.js`. Each feature owns its reducer and its API file under `features/`. Components read state with `useSelector` and change it with `useDispatch`. Redux Logger prints every action in the browser console while you develop.

## Run it

```bash
npm install
npm start        # http://localhost:3000
```

Other scripts: `npm test` and `npm run build`.

## License

MIT
