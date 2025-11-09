# Angular 19 Module Federation Demo

This is a demo project featuring a shell and a remote application built with Angular 19, utilizing Module Federation 19 via Webpack.

## Getting Started

1. Install dependencies: `npm install` only on shell and inside remotes insert on bash terminal this: **ln -s ../shell/node_modules/ ./** for symbolic folder link
2. Run the shell: `ng serve shell`
3. Run the remote: `ng serve remote`
4. Open your browser to `http://localhost:4200`

## Create remote or shell

1. ng new <name>
2. ng add @angular-architects/module-federation@**version-number or empty for latest** --project <shell/remote>