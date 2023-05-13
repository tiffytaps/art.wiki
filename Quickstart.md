# Quickstart

### On the server
Copy `example.env` to `.env` and update the configuration.

```console
$ cp example.env .env
$ vi .env
```

And start the service.

```console
$ make start
```

### At the domain name registrar
Configure the DNS settings to point to the mail sever.

| Type        | Host   | Value               |
| ----------- | ------ | ------------------- |
| `A Record`  | `mail` | `<ip-address>`      |
| `MX Record` | `@`    | `mail.mydomain.com` |
