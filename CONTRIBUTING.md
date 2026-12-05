# Contributing

Thanks for wanting to help. AstroSynth is a synthwave arcade shooter that runs in the browser with plain HTML, CSS and JavaScript.

## Ways to help

- **Found a bug or have an idea?** Open an issue and tell me what you saw, what you expected, and how to reproduce it. Screenshots are welcome.
- **Want to change something?** Small fixes can go straight to a pull request. For anything bigger, please open an issue first so we can agree on the direction before you spend your time.
- **Found a security problem?** Please don't file it publicly. See [SECURITY.md](SECURITY.md).

## Working on it

There is no build step and no dependencies. Serve the folder with any static server and open it:

```sh
python3 -m http.server 8000
```

Then visit http://localhost:8000. There is no automated test suite, so please play a round (keyboard, and touch or gamepad if you touched those) before you open a pull request. Code lives in `src/`; keep it vanilla JavaScript with no frameworks or libraries, as the existing files are.

## Pull requests

Keep each one focused on a single thing and say in the description what changed and how you checked it. Match the style of the code around your change.

## License

This project is licensed under the [GNU Affero General Public License v3.0](LICENSE). By submitting a contribution you agree that it is released under that same license. There is no separate agreement to sign.

## Be kind

Everyone here is expected to follow the [Code of Conduct](CODE_OF_CONDUCT.md). Thank you for being part of this.
