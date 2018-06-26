### This feature is only present on the `dev` branch / image.

**It's still considered experimental and subject to change.**

You can generate certificate that are not tied to containers environment variable by [mouting](https://github.com/JrCs/docker-letsencrypt-nginx-proxy-companion/wiki/Persistent-data#host-volumes) a user configuration file inside the container at `/app/letsencrypt_user_data`. The user configuration file is a collection of bash variables and array, and follows the syntax of the `/app/letsencrypt_service_data` file that get created by **docker-gen**.

### Required configuration parameters:

`LETSENCRYPT_STANDALONE_CERTS` : a bash array containing identifier(s) for you standalone certificate(s). Each element in the array has to be unique. Those identifiers are internal to the container process and won't ever be visible to the outside world or appear on your certificate.

`LETSENCRYPT_uniqueidentifier_HOST` : a bash array containing domain(s) that will be covered by the certificate corresponding to `uniqueidentifier`.

Each identifier in `LETSENCRYPT_STANDALONE_CERTS` must have its own corresponding `LETSENCRYPT_uniqueidentifier_HOST` array.

**Minimal example generating a single certificate for a single domain:**

```bash
LETSENCRYPT_STANDALONE_CERTS=('uniqueidentifier')
LETSENCRYPT_uniqueidentifier_HOST=('yourdomain.tld')
```

**Example with multiple certificates and domains:**

```bash
LETSENCRYPT_STANDALONE_CERTS=('web' 'app' 'othersite')
LETSENCRYPT_web_HOST=('yourdomain.tld' 'www.yourdomain.tld')
LETSENCRYPT_app_HOST=('myapp.yourdomain.tld' 'myapp.yourotherdomain.tld' 'service.yourotherdomain.tld')
LETSENCRYPT_othersite_HOST=('yetanotherdomain.tld')
```

### Optional configuration parameters:

Those are all single bash variables.

`LETSENCRYPT_uniqueidentifier_EMAIL` : must be a valid email and will be used by Let's Encrypt to warn you of impeding certificate expiration (should the automated renewal fail).

`LETSENCRYPT_uniqueidentifier_KEYSIZE` : determines the size of the requested private key (in bit, defaults to 4096).

`LETSENCRYPT_uniqueidentifier_TEST` : if set to true, the corresponding certificate will be a test certificates: it won't have the 5 certs/week/domain limits and will be signed by an untrusted intermediate (ie it won't be trusted by browsers).

`LETSENCRYPT_uniqueidentifier_ACCOUNT_ALIAS` : see the [ACME account keys doc](https://github.com/JrCs/docker-letsencrypt-nginx-proxy-companion/wiki/Let's-Encrypt-and-ACME#disable-account-keys-re-utilization)

### Proxying to something else than a Docker container

Please see the [**nginx-proxy** documentation](https://github.com/jwilder/nginx-proxy#proxy-wide).

No support will be provided on the **letsencrypt-nginx-proxy-companion** repo for proxying related issues or questions.