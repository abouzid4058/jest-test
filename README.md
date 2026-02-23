# jest-test

Unit testing practice using Jest — Module 4, Week 3, Day 1 Homework.

This repository contains two separate app test projects:

---

## 1. expapp-test — Node/Express API with Jest & Supertest

A simple Node.js + Express REST API tested using Jest and Supertest.

### Setup

```bash
cd expapp-test
npm install
```

### Run Tests

```bash
npm test
```

### Endpoints

| Route | Description |
|-------|-------------|
| `GET /` | Returns greeting message with date |
| `GET /todo` | Returns all todos |
| `GET /todo/:id` | Returns a single todo by ID |
| `GET /joke` | Returns a random Chuck Norris joke |

### Test Cases

- **Returns all todos** — verifies `/todo` returns 3 items
- **Returns a todo with id:2** — verifies correct todo by ID
- **Should retrieve a random Chuck Norris joke** — verifies joke value is truthy
- **No 2 Chuck Norris jokes will be the same** — verifies two joke calls return different values

---

## 2. vueapp-test/my-app — Vue 3 App with Jest Unit Testing

A Vue 3 app scaffolded with Vue CLI, with unit testing via `@vue/test-utils` and Jest.

### Setup

```bash
cd vueapp-test/my-app
npm install
```

### Run Dev Server

```bash
npm run serve
```

Visit `http://localhost:8080`

### Run Unit Tests

```bash
npm run test:unit
```

### Test Cases

- **MessageComponent renders props.msg when passed** — verifies the component correctly renders the `msg` prop
