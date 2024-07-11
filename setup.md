# CDNs
css
```css
<link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/css/bootstrap.min.css" rel="stylesheet" integrity="sha384-QWTKZyjpPEjISv5WaRU9OFeRpok6YctnYmDr5pNlyT2bRjXh0JMhjY6hW+ALEwIH" crossorigin="anonymous">

```

javascript
```html
<script src="https://cdn.jsdelivr.net/npm/@popperjs/core@2.11.8/dist/umd/popper.min.js" integrity="sha384-I7E8VVD/ismYTF4hNIPjVp/Zjvgyol6VFvRkX/vR+Vc4jQkC+hVqc2pM8ODewa9r" crossorigin="anonymous"></script>
<script src="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/js/bootstrap.min.js" integrity="sha384-0pUGZvbkm6XF6gxjEnlmuGrJXVbNuzT9qBBavbLwCsOGabYfZo0T0to5eqruptLy" crossorigin="anonymous"></script>
```
# sass
1. vscodeに live sass compiler をインストール
2. npm install bootstrap
3. mkdir scss; touch scss/custom.scss を実行して、以下を custom.scss に貼り付ける
```scss
@import "../node_modules/bootstrap/scss/bootstrap";
```
4. vscode下の Watch Sass をクリックすると、scss/　以下に 専用のcssが生成されるので、これを index.html で利用する。

custom.scss 内で変数を変更する場合は https://getbootstrap.com/docs/5.2/customize/sass/ を参照する。