This setup will setup vs-code so you can edit code inside container.

It'll come with Pylint & ESLint

- ESLint [Google JavaScript style guide]
  - Indent: 4 space // Because frappe use 4 space.
- Pylint [Flake8]

## Prerequisite

Download & Install Visual Studio Code Insiders

[Visual Studio Code Insiders](https://code.visualstudio.com/insiders/)

Clone repository

`git clone https://github.com/pipech/erpnext-docker-debian.git`

Pull image

`docker pull pipech/erpnext-docker-debian:mas-py3-latest`

## Make sure that EOL of `entrypoint.sh` file is LF

 - **Please make sure that EOL of `entrypoint.sh` file is LF**, before build image or start container.

## Open folder

Open Visual Studio Code Insider

 - Open Command Palette (Ctrl + Shift + P)

 - Type-in & Select `Remote-Containers: Open Folder In Container`

 - Open folder `.\erpnext-docker-debian\development_setup_vscode`

## Usage

### To start server you can use either of these options.

 - Debug tools: `bench-start` > This will start bench normally, it'll reload script dynamically but it can't use debug tools.

 - Debug tools: `bench-py-debug` > This will start bench with debug tools you can use vs-code debug tools to debug python code, but it won't reload script dynamically you have to press (Ctrl + Shift + F5) to reload.

 - Execute `bench serve` in bench folder. It'll start bench normally without debug tools.

### To share file between Host & Container use `shared_vscode_dev` folder. Which locate in

 - Container > `/home/frappe/bench/apps/shared_vscode_dev`

 - Host > `.\erpnext-docker-debian\development_setup_vscode\shared_vscode_dev`

### ERPNext Login

	User: administrator
	Pass: 12345

### Database connection As Root

	User: root
	Pass: travis

### Database connection

	Host: localhost:3306
	User: remote
	Pass: 12345

## Note

If Debug tools: `bench-start` won't work with `/home/frappe/bench/apps/../env/bin/python: No module named bench_helper` error message. You have to reinstall Werkzeug to version 0.14 by type in these command in bench folder.

	. /home/frappe/bench/env/bin/activate
	pip install 'Werkzeug==0.14.1' --force-reinstall
	deactivate