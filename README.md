# cosmos-zsh

Z Shell for Cosmos: autosuggestions, spelling correction, plugin ecosystem. The default shell.

Atlas package `com.cosmos.shell.zsh` (`kind: shell`). Install and switch in Cosmos tty1:

```sh
atlas install zsh
os shell set zsh
```

The prompt template (`{host}%`, upstream default: `%m%#`) lives in `app/shell.json` and is applied
by the Cosmos shell when this package is installed. Features: autosuggestions, spelling-correction, extended-globbing, plugin-system.

Default config upstream ada di folder `.config/` repo ini (salinan terpasang ada di `app/.config/`).
