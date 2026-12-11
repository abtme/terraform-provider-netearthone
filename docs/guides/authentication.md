# Authentication Guide

The NetearthOne provider authenticates using your **Reseller ID** (`auth_userid`) and an **API key**. This guide explains how to find both and configure them for use with Terraform.

---

## Step 1 — Find your Reseller ID

1. Log in to your [NetearthOne Reseller Control Panel](https://manage.netearthone.com)
2. Click the **user profile icon** in the top-right corner
3. Select **Manage Profile**
4. Your **Reseller ID** is the first field shown — note it down

This is the value you will use for `auth_userid` / `NETEARTHONE_AUTH_USERID`.

---

## Step 2 — Get your API key

1. In the control panel, go to **Settings → API**
2. Click **View API key**
3. Copy the alphanumeric key from the secure pop-up

> **Regenerating your key:** Clicking **Regenerate** immediately invalidates the old key. Any existing scripts or tools using the old key will stop working instantly.

This is the value you will use for `api_key` / `NETEARTHONE_API_KEY`.

---

## Step 3 — Whitelist your IP address

The NetearthOne API only accepts requests from whitelisted IP addresses.

1. Go to **Settings → API** in the control panel
2. Enter your public IP address under **Whitelist your IP Addresses**
3. Click **Save whitelisted IP addresses**

> Whitelisting takes **30–60 minutes** to activate. Up to 3 IPs are allowed. Contact NetearthOne support to add more.

To find your current public IP:
```bash
curl -s https://checkip.amazonaws.com
```

---

## Step 4 — Configure the provider

### Option A — Environment variables (recommended)

Set these in your shell before running Terraform. This keeps credentials out of your `.tf` files entirely.

```bash
export NETEARTHONE_AUTH_USERID=12345
export NETEARTHONE_API_KEY="your-api-key-here"
```

Add them to `~/.bashrc` or `~/.zshrc` to persist across sessions:

```bash
echo 'export NETEARTHONE_AUTH_USERID=12345' >> ~/.bashrc
echo 'export NETEARTHONE_API_KEY="your-api-key-here"' >> ~/.bashrc
source ~/.bashrc
```

Then your provider block needs no credentials at all:

```hcl
provider "netearthone" {}
```

### Option B — Provider block

```hcl
provider "netearthone" {
  auth_userid = 12345
  api_key     = "your-api-key-here"
}
```

> Never commit real credentials to source control. If using this approach, store the values in a `terraform.tfvars` file and add it to `.gitignore`.

### Option C — Terraform variables + environment

Pass credentials as Terraform variables, set via environment:

```bash
export TF_VAR_netearthone_api_key="your-api-key-here"
export TF_VAR_netearthone_auth_userid=12345
```

```hcl
variable "netearthone_auth_userid" { type = number }
variable "netearthone_api_key"     { type = string; sensitive = true }

provider "netearthone" {
  auth_userid = var.netearthone_auth_userid
  api_key     = var.netearthone_api_key
}
```

---

## Sandbox / Testing

NetearthOne provides a sandbox environment at `https://test.httpapi.com`. Set the `base_url` to use it:

```bash
export NETEARTHONE_BASE_URL="https://test.httpapi.com"
```

or in the provider block:

```hcl
provider "netearthone" {
  base_url = "https://test.httpapi.com"
}
```

> The sandbox uses the same credentials as production.
