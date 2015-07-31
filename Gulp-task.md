Gulp runs the default task by default.

***js
var runSequence = require('run-sequence');
gulp.task('default', function(callback){
    runSequence('build', callback);
})
***
Because gulp can run the tasks async, so we can use _run-sequence_ lib.
We need to provide a callback as a async hint to tell gulp using async.

The hint can be a string, function and callback.

***js
gulp.task('build', function(callback) {
    runSequence('clean', 'copy-build', callback);
});

gulp.task('clean', function() {
    
});

gulp.task('copy-build', ['copy-assets','copy-js','copy-vendor-js']);

gulp.task('copy-assets', function() {

});

gulp.task('copy-js', function() {

});

gulp.task('copy-vendor-js', function() {

});
***

In 'build' task, we run 'clean' and 'copy-build' task at the same time.

In 'copy-build', we define three sub-tasks which copy-build should work.