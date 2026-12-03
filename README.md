# OLL & PLL Trainer

OLL & PLL Trainer is a Windows desktop app for practicing last-layer recognition on a 3×3 cube. It presents a setup scramble from a solved cube while keeping the case and solution hidden, so you can focus on recognizing the pattern before revealing the answer.

## Features

- Practice the standard 57 OLL and 21 PLL cases, choosing which cases to include in a session.

  ![Case selection library menu](docs/screenshots/Menu.png)

- Start each round with a setup scramble derived from the case algorithm and keep the case details hidden until you reveal them.

  ![Blind recognition with the setup scramble and hidden solution](docs/screenshots/Solve.png)

- Edit algorithms in the app and import or export the case database as JSON.
- View 2D case previews: OLL diagrams highlight the yellow top face, while PLL diagrams show colored pieces and permutation arrows.

  ![Revealed solution, 2D case pattern, and playback controls](docs/screenshots/Solution.png)

- Enable optional random AUF (`U`, `U'`, or `U2`) during practice.
- Review the solution in a 3D `TwistyPlayer` cube with Play / Restart, speed control, and step-by-step move controls.

  ![3D cube move visualizer](docs/screenshots/3dvisualizer.png)

- Choose a light or dark theme. Case data, selected cases, theme, and practice stats are saved locally in the app.

## Download for Windows

Download the latest Windows installer or portable `.exe` from the project's [GitHub Releases](../../releases) page. Run the installer, or launch the portable executable directly.


### Note : This project is vibecoded, if you like the tool star the repo, if you want to contribute just keep in mind it's a vibecoded application

## Run from source

Install a current version of Node.js, then run these commands from the project folder:

```bash
npm install
npm run dev
```

To build the Windows installer and portable executable:

```bash
npm run dist:win
```

Build output is written to `release/`. The development command runs the Vite app in a browser. To launch the Electron desktop window during development, use `npm run electron:dev`.

## Algorithm JSON and local data

Use **Export JSON** to download the current algorithm database as `last-layer-algorithms.json`. Use **Import JSON** to load a compatible JSON array containing case IDs, types (`OLL` or `PLL`), names, categories, solution algorithms, and setup algorithms. Algorithms are checked as cube notation on import and when saved in the editor. When editing a solution, its inverse is used to update the setup scramble automatically; the setup can also be adjusted manually.

The app stores the case database, selected cases, theme, and practice stats in the browser's local storage within the app. This data remains on the local device and is separate from the exported JSON file. Export a copy if you want to back up or move your edited algorithms.

## License

This project is licensed under the MIT License. See [LICENSE](LICENSE).
