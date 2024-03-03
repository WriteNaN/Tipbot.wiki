# Prerequisites
- [git](https://git-scm.com/)
- [bun](https://bun.sh/)
- [docker](https://docker.io)


first off, you would want to clone the repository. navigate to the folder you're gonna be working on and run:

```bash
git clone https://github.com/WriteNaN/Tipbot .
```

now you can copy .env.example to a .env file and configure accordingly, you might want to host nodes on your own or find someone who would host for you.

next up, run:

```bash
bun run deploy
```

perfect! that's it, now let docker do the magic 👏 