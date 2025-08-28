

nvm install 18
nvm use 18
node -v
rmdir /s /q node_modules
del package-lock.json
npm install

set NODE_OPTIONS=--openssl-legacy-provider
npm start

