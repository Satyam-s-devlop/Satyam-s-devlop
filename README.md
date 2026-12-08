![Satyam Shukla — JavaScript, React and Node.js](https://raw.githubusercontent.com/Satyam-s-devlop/Satyam-s-devlop/main/portfolio-header.svg)

Hi, I’m Satyam. I build things for the web with React, and I’m learning how the Node.js tools behind those apps work. Lately that’s taken me from movie playback in the browser to tracking down bugs in a desktop app toolkit.

## CinemaHub

CinemaHub is my React app for exploring films from the Internet Archive. Pick a title and the player checks which video files and subtitles the archive actually has. One detail to try locally: start a film in a second CinemaHub tab and the first tab pauses.

Built with **React, Vite and Tailwind CSS**. [Explore CinemaHub and run it locally →](https://github.com/Satyam-s-devlop/cinemahub#get-started)

## Open source · Neutralinojs CLI

- **When a release lookup goes wrong.** A malformed response could crash the CLI before it reached its nightly fallback. My pull request proposes a fix with regression tests for three kinds of invalid responses. [Read the patch →](https://github.com/neutralinojs/neutralinojs-cli/pull/480)
- **Why would a folder named `blog` break auto-reload?** A wildcard in the log-file filter also matched the name of the folder. The report compares real edits under `blog/` and `news/` so you can reproduce it. [See the reproduction →](https://github.com/neutralinojs/neutralinojs-cli/issues/481)
