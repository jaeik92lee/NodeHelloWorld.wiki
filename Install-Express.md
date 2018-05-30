# Install Express
- ejs view engine으로 express 시작하기
- ejs view engine을 html로 변경할 예정

```
$ npm install -gd express-generator
$ npm install --save ejs
$ express --view=ejs 'project name'
```

```js
// app.js
// app.js의 view engine 부분을 아래와 같이 변경
app.engine('html', require('ejs').renderFile);
app.set('view engine', 'html');
```

```
$ npm start
// localhost:3000 에서 확인
```

## Error 처리
--> Cannot find module '...' <br/>
--> npm install --save '...'