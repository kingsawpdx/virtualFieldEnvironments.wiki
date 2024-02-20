1) Make a local directory.  Change  to new directory.
```
mkdir virtual_field_env
cd virtual_field_env
```
2) Clone the repo into your local directory from within the project root directory:
```
git clone https://github.com/kingsawpdx/virtualFieldEnvironments.git
```
3)  Install npm
```
npm install
```
Troubleshooting: If you have errors you may need to update node.js on your local machine
```
node -v
nvm install --lts
nvm alias default v20.11.1
npm install -g npm@latest
npm i
```
4) Run the project
```
npm run dev
```
5) o + return to open in browser