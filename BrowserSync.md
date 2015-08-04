### Install:
```bash
npm install browser-sync gulp --save-dev
```

### Using: 
```js
browserSync = require('browser-sync'),
reload = browserSync.reload;

gulp.task('browser-sync', function() {
    browserSync({
        proxy: 'localhost:3030'
    });
});

gulp.task('default', function(callback) {
    runSequence('build', ['browser-sync','watch'], callback);
});

gulp.task('jade-public', function() {
    return gulp.src('./public/**/*.jade')
        .pipe(plumber())
        .pipe(gulp.dest('./build/public'))
        .pipe(reload({stream: true}));
```