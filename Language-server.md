## Amandus language server

Amandus uses [language servers](https://microsoft.github.io/language-server-protocol/) to provide features like auto complete, go to definition, and documentation on hover. In short, a language client connected to the editor sends its contents to be analyzed in the backend by the language server. The server then responds, providing the aforementioned features depending on the content. A websocket is used in the connection between the client and the server.

Currently Amandus is configured with a [language server for robot framework by Robocorp](https://github.com/robocorp/robotframework-lsp), however adding support to additional languages is possible. [Amandus language server repository](https://github.com/Ohtu-project-Eficode/robot-language-server) is configured with [jsonrpc-ws-proxy](https://github.com/wylieconlon/jsonrpc-ws-proxy) to serve as a proxy for any number of language servers. Every supported language needs its own language server.

To add support for a new language, you should
  * clone/download and install the server's code in [launch.sh](https://github.com/Ohtu-project-Eficode/robot-language-server/blob/master/launch.sh), which is executed when the [docker container](https://hub.docker.com/repository/docker/ohtuamandus/robot-language-server) is run.
  * add an entry for the language in [servers.yml](https://github.com/Ohtu-project-Eficode/robot-language-server/blob/master/servers.yml). The entry needs to contain the executable (eg. python or node) and path to the entry point of the server.
  * initialize a language client for the added language in frontend, as is done for robot framework [here](https://github.com/Ohtu-project-Eficode/Amandus/blob/staging/frontend/src/utils/monacoInitializer.ts).

By default Amandus will start the language server to port `5555`.

## react-app-rewired

Since the [language client](https://www.npmjs.com/package/@codingame/monaco-languageclient) used by Amandus contains some dependencies that are not supported when run in a browser environment, additional configuration for webpack is required. This is handled by [react-app-rewired](https://www.npmjs.com/package/react-app-rewired) that allows modifying the webpack configurations without ejecting the create-react-app project. The configuration file can be found [here](https://github.com/Ohtu-project-Eficode/Amandus/blob/staging/frontend/config-overrides.js).