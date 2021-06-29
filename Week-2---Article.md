# How to optimize your website performance to the max? 📈

In this article, I will be explaining how to optimize your website's performance, which causes it to run faster in the most optimal way possible. 
While writing this article, I also will be using my own experiences with performance optimizations while working on projects in this minor.

## What is performance optimization?

Websites nowadays are being judged by the visitors in a split second. The first view is very important. If the website takes ages to load, lags, or doesn't render completely, visitors will immediately lose their interest and leave the website. To prevent this from happening, your website's performance should be optimized very well. 

Performance optimization is a way to make, in this case, a website work as effectively as possible. Its goal is to make the content on your website load as fast as possible, without removing content. Performance optimization should always be a top priority while creating a website. 

## What different techniques are there to optimize your website's performance?

There are a lot of ways to optimize your website's performance. I give a various amount of ways to optimize your website. These performance optimizations were also used in projects made by me, during this Minor. Here are a couple of ways to optimize your website's performance:

- Code Minification

Code minification is a famous way to optimize the loading speed of your website. Basically, what code minification does, is removing unnecessary characters from your code without changing its functionality. Unnecessary characters include characters like spaces and new lines. Removing these characters will cause a faster loading speed, because the code is all on one line. Code minification reduces the size of the source code. This results in a faster transitioning speed from the server to the client. 

To minify your code, you can use a JavaScript tool named Gulp.js. Here is an example I used in a project: 
```
gulp.src('public/js/*.js')
        .pipe(uglify())
        .pipe(gulp.dest('public/dist'))

```

## How to test the result?
Lighthouse/etc.?

## Sources

https://en.wikipedia.org/wiki/Minification_(programming)
