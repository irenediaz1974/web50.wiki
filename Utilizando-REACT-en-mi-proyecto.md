`npm install react react-dom`
`npm install @babel/core @babel/preset-react @babel/preset-env babel-loader`

## Para configurar Babel y Webpack, sigue estos pasos:

1. Instala Webpack y sus dependencias:

`npm install webpack webpack-cli webpack-dev-server`

2. Crea un archivo de configuración de Webpack (webpack.config.js):

```const path = require('path');

module.exports = {
    entry: './src/index.js',
    output: {
        path: path.resolve(__dirname, 'dist'),
        filename: 'bundle.js'
    },
    module: {
        rules: [
            {
                test: /\.js$/,
                exclude: /node_modules/,
                use: {
                    loader: 'babel-loader'
                }
            }
        ]
    },
    devServer: {
        contentBase: path.join(__dirname, 'dist'),
        compress: true,
        port: 9000
    }
};
```

3. Crea un archivo de configuración de Babel (.babelrc):

```
{
    "presets": ["@babel/preset-env", "@babel/preset-react"]
}
```
4. Estructura de archivos:

```
/project-root
  /src
    index.js
  /dist
    index.html
  package.json
  webpack.config.js
  .babelrc
```

5. Contenido de index.html en la carpeta dist:

``` 
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>React App</title>
</head>
<body>
    <div id="root"></div>
    <script src="bundle.js"></script>
</body>
</html>
```

6. Scripts en package.json:

```
"scripts": {
    "start": "webpack serve --mode development",
    "build": "webpack --mode production"
}
```

