You can get Panopticon either as a pre-built package (recommended), or by building it from its sources. 

## Pre-built package

Download the installation package [from the Releases page](https://github.com/akeeba/panopticon/releases). The latest version is listed towards the top of the page.

Extract the ZIP file you downloaded into the web root of the domain or subdomain you're installing Panopticon in. In most cases it's called `public_html`, `htdocs`, `www`, or is named after the domain or subdomain name you are installing Panopticon in.

You can now run the [web installer](Web-Installer.md) or use the [CLI setup](CLI-setup.md) method.

## Install from Git

If you are an advanced user you can download Panopticon directly from Git. On top of [the minimum requirements](Home.md#requirements) you will also need:
* Command-line access to your server, e.g. over SSH.
* The PHP CLI executable in your path.
* [Composer](https://getcomposer.org/) installed, and in your path. We recommend using the latest Composer version.
* [NPM](https://www.npmjs.com/) installed, and in your path. We recommend using Node.js version 16 or later.

Clone the repository. We recommend cloning either the `main` branch, or a specific version. For example:
```bash
git clone -b main --depth 1 https://github.com/akeeba/panopticon.git my_folder 
```
for the main branch, or
```bash
git clone -b tags/1.0.0 --depth 1 https://github.com/akeeba/panopticon.git my_folder 
```
for version 1.0.0. Please note that `my_folder` is the path where the repository will be cloned, i.e. the web root of the (sub)domain where you want to install Panopticon.

After the clone is complete you need to go into that folder and run `composer install`. For example:
```bash
cd my_folder
composer install
```

This will automatically retrieve all dependencies, run `npm install`, and prepare the static resources (CSS, JavaScript, web fonts, images, etc).

You can now run the [web installer](Web-Installer.md) or use the [CLI setup](CLI-setup.md) method.