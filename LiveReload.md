Install:
```bash
npm install gulp-connect --save-dev
```

Using:
```js
var connect = require('gulp-connect');

gulp.task('connect', connect.server({
    root: ['./build'],
    open: {browser: 'Google Chrome'}
}));

gulp.task('jade', function() {
    return gulp.src('./public/**/*.jade')
        .pipe(connect.reload())
        .pipe(jade())
        .pipe(gulp.dest('./build/public'));
});
```