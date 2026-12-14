<p align="center">
  <a href="https://pirs.host/en/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/pirs-host/.github/main/pirs-logo-white.svg">
      <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/pirs-host/.github/main/pirs-logo-navy.svg">
      <img src="https://raw.githubusercontent.com/pirs-host/.github/main/pirs-logo-navy.svg" width="224" alt="PIRS">
    </picture>
  </a>
</p>

<p align="center"><strong>Cloud, dedicated and game servers in Europe</strong><br>
A hosting platform by <a href="https://esimpson.org/">ESIMPSON</a></p>

<p align="center">
  <a href="https://pirs.host/en/">Website</a> &nbsp;·&nbsp;
  <a href="https://pirs.host/en/developers/">API docs</a> &nbsp;·&nbsp;
  <a href="https://pirs.host/api/v1/openapi.json">OpenAPI</a> &nbsp;·&nbsp;
  <a href="https://pirs.host/en/status/">Status</a>
</p>

## Infrastructure as code

| Tool | Use it to |
| :--- | :--- |
| **[Terraform](https://github.com/pirs-host/terraform-provider-pirs)** | Provision servers, register SSH keys and manage firewall rules. [HCL example](https://github.com/pirs-host/terraform-provider-pirs/tree/main/examples/complete) |
| **[Ansible](https://github.com/pirs-host/ansible-collection-cloud)** | Group hosts by region, project or tag and run playbooks against them. [YAML examples](https://github.com/pirs-host/ansible-collection-cloud/tree/main/examples) |

### List running servers with Ansible

Install [`pirs.cloud`](https://pirs.host/en/developers/#iac) and set `PIRS_API_KEY` to a read-only key. Save this as `pirs.yml` and run `ansible-inventory -i pirs.yml --graph`.

```yaml
plugin: pirs.cloud.pirs
only_running: true
```

## Network tools and DNS

- **[PIRS Check](https://pirs.host/check/)** tests whether a site, server or port is reachable from mobile and fixed networks across Russia.
- Our **[Domain Connect template](https://github.com/Domain-Connect/Templates/blob/master/pirs.host.email.json)** defines the DKIM, SPF and DMARC records for [PIRS Email](https://pirs.host/developers/mail/).

---

[Help center](https://pirs.host/en/help/) · [Support](https://t.me/pirssupportbot) · [Release news](https://t.me/pirshost)
