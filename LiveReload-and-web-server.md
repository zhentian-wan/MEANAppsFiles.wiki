Install gulp-connect:
```bash
npm install gulp-connect --save-dev
```

```js
var connect = require('gulp-connect');

gulp.task('connect', connect.server({
    root: ['./build'],
    open: {browser: 'Google Chrome'}
}));
```

Every time jade files changed, we want it reloaded:
```js
gulp.task('jade', function() {
    return gulp.src('./public/**/*.jade')
        .pipe(jade())
        .pipe(gulp.dest('./build'))
        .pipe(connect.reload()); // add this
});
```

You can also add this reload to css, stylus and js file. As well as default task.