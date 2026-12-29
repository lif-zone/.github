<h1 align="center"><a href="https://lif.net">LIF</a>:
  Run apps straight from <a href="https://lif.net/?webapp=github:lif-zone/lif-basic">GitHub</a></h1>

<p align="center">
  <a href="https://lif.net">
    <img src="https://raw.githubusercontent.com/lif-zone/lif-kernel/main/lif_coin.svg" alt="LIF" height="120">
  </a>
</p>

<p align="center">
  <strong>LIF · Liberty, Independence, Freedom</strong><br>
  LIF is an open-source operating system that runs in your browser.<br>
  It loads source code directly from GitHub, GitLab or npm.<br>
  The Lifcoin blockchain connects each app’s domain name to its source code.
</p>

<p align="center">
  <strong><a href="https://os.lif.net">Open the desktop</a></strong>
  · <a href="https://start.lif.net">Browse apps</a>
  · <a href="https://wallet.lif.net">Open a wallet</a>
  · <a href="https://whois.lif.net">Find a free domain</a>
</p>

---

### Try LIF in a browser tab

- **Office** · [Write a document](https://docs.lif.net) · [Open a spreadsheet](https://sheets.lif.net) · [Edit a PDF](https://pdf.lif.net) · [Start a video call](https://meet.lif.net)
- **Lifcoin** · [Mine coins](https://wallet.lif.net/mine) · [Explore the blockchain](https://explorer.lif.net) · [Look up a domain](https://whois.lif.net)
- **Full nodes** · Run a [Lifcoin node](https://fullnode.lif.net/lif) or a [Bitcoin node](https://fullnode.lif.net/btc) from the same [JavaScript code](https://github.com/lif-zone/lif-coin).

### Publish your first app

[Try the React demo](https://lif.net/?webapp=github:lif-zone/lif-basic). Move your mouse to scatter confetti,
then [look at the three files behind it](https://github.com/lif-zone/lif-basic).
A service worker loads the dependencies and compiles JSX in the browser,
so you can publish straight from your repository without a build step or an app server.

1. Fork [lif-basic](https://github.com/lif-zone/lif-basic/fork), edit `main.jsx` and push your changes.
2. Open `https://lif.net/?webapp=github:YOUR-USERNAME/lif-basic` with your GitHub username.
3. [Register a free domain](https://wallet.lif.net/get_domain) and set its webapp to `github:YOUR-USERNAME/lif-basic`.

Register once and your app opens at both `your-name.lif.net` and `your-name.pub.site`.

### Run LIF locally with Node.js

| What to run | Command | Where to use it |
| --- | --- | --- |
| [Your app](https://github.com/lif-zone/lif-basic) from its project directory | `npx lif-serve` | `http://localhost:3000` |
| [A LIF gateway](https://github.com/lif-zone/lif-kernel#run) for all LIF sites | `npx lif-gateway` | `http://localhost:1842` |
| [A Lifcoin full node](https://github.com/lif-zone/lif-coin#in-nodejs) | `npx lif-coin` | Terminal |

[About LIF](https://github.com/lif-zone/lif) · [How the kernel works](https://github.com/lif-zone/lif-kernel) · [Explore the repositories](https://github.com/orgs/lif-zone/repositories)
