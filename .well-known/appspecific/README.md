Tesla Fleet API requires the application's public key to be served at:

    https://bitofmind.com/.well-known/appspecific/com.tesla.3p.public-key.pem

Generate the key pair with Tesla's tooling, then commit the PUBLIC key here as
`com.tesla.3p.public-key.pem`. The private key never leaves the machine running
the command proxy — do not commit it.

The `.nojekyll` file at the repository root is required: without it GitHub Pages
runs Jekyll, which silently ignores dot-directories and this path 404s.
