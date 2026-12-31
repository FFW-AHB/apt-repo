# apt-repo

Central FFW-AHB Debian package archive.

[Browse packages and archive files](https://ffw-ahb.github.io/apt-repro/)

## Use the archive

The archive targets Debian 12 (`bookworm`) and Debian 13 (`trixie`). Available architectures vary by package. Ubuntu compatibility has not been verified.

1. Download the public signing key and check its fingerprint.

   ```sh
   curl --fail --location --output apt-repo.asc https://ffw-ahb.github.io/apt-repro/apt-repo.asc
   gpg --show-keys --fingerprint apt-repo.asc
   ```

   The expected fingerprint is `D5273599C7E324C5FDBEE712AA5C23EE090E56D1`.

2. If the fingerprint matches, install the key and register the archive. Set `suite=trixie` for Debian 13.

   ```sh
   suite=bookworm
   sudo install -d -m 0755 /etc/apt/keyrings
   sudo install -m 0644 apt-repo.asc /etc/apt/keyrings/ffw-ahb-apt-repro.asc
   printf 'Types: deb\nURIs: https://ffw-ahb.github.io/apt-repro/\nSuites: %s\nComponents: main\nSigned-By: /etc/apt/keyrings/ffw-ahb-apt-repro.asc\n' "$suite" | sudo tee /etc/apt/sources.list.d/ffw-ahb-apt-repro.sources > /dev/null
   ```

3. Refresh the indexes and install a package. Replace `PACKAGE_NAME` with the name of the package you want.

   ```sh
   sudo apt-get update
   apt-cache policy PACKAGE_NAME
   sudo apt-get --simulate install PACKAGE_NAME
   sudo apt-get install PACKAGE_NAME
   ```

   

   
