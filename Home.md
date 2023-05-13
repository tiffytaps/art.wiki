# virtualmail 💌 ⏩

## Installation

Configure the DNS settings to point to the mail sever.

| Type        | Host   | Value               |
| ----------- | ------ | ------------------- |
| `A Record`  | `mail` | `<ip-address>`      |
| `MX Record` | `@`    | `mail.mydomain.com` |

Copy `example.env` to `.env` and update the configuration.

```console
$ cp example.env .env
$ vi .env
```

And start the service.

```console
$ make start
```