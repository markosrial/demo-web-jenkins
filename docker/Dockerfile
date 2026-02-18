FROM node:22-alpine

WORKDIR /app

RUN npm i -g serve @runtime-env/cli

COPY dist dist
COPY .runtimeenvschema.json .runtimeenvschema.json

# Define env default values
ENV VITE_APP_CONFIG_AAA="Prueba123"

EXPOSE 3000

CMD ["sh", "-c", "npx -p @runtime-env/cli runtime-env gen-js --output-file dist/runtime-env.js && serve -s dist -l 3000"]