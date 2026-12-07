## Quote Generator

React app that shows quotes in sequential or random mode, one click at a time.

- Live app: https://sairohitp.github.io/quote-generator/
- Project page: https://sairohitp.github.io/quote-generator/project/
- All projects: https://sairohitp.github.io/portfolio/

### Features

- Sequential mode
- Random mode
- Built with React and JSX

### Tech stack

React (Create React App) with JSX.

### About this project

#### Welcome Developers

This is a very basic implementation of a sequential / random – text / quote generator. it uses core ReactJS and JSX to power through. Although, a similar model can be achieved without the use of React, and only JS.

#### Pitch

An APP that can generate quotes brodly in two different modes – sequentially or randomly. The user has the ability to glide back and forth the current quote, and also being able to copy the displayed content into their PC's clipboard without dragging their mouse and right clicking and spending 2 nanoseconds to search for the "copy" option in their manu, when they can just do it right away.

#### Disclaimer

Due to time crunch and the exam season going on, I wasn't able to add functionalty to the ramining buttons, and only "Generate" button works for now, which randomly picks a quote and it's author from an array of such similar data being fetched as an API, feeding it right into my App's belly. Consuming this available information. Excluding this bustle, above mentioned functionality can be added & implemented easily.

#### Conclusion

Thanks for bearing with this project. Hope it's helpful & knowledgeable

### Run locally

| Task | Command |
|---|---|
| Install | `npm install` |
| Run the dev server | `npm start` |
| Build | `npm run build` |
| Build the project page | `make site` |
| Preview the project page | `make serve`, then visit http://localhost:8000 |
| Run the tests | `make test` |
| Run in Docker | `make docker`, then visit http://localhost:8080 |

### Project structure

| Path | Contents |
|---|---|
| `README.md` | This file |
| `package-lock.json` | File |
| `package.json` | npm scripts and dependencies |
| `public` | Static assets |
| `src` | Application source |
