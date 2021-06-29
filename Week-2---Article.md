# How to optimize your website's performance? 📈

In this article, I will be explaining how to optimize your website's performance, which causes it to run faster. 
While writing this article, I also will be using my own experiences with performance optimizations while working on projects in this minor.

## What is performance optimization?

Websites nowadays are being judged by the visitors in a split second. The first view is very important. If the website takes ages to load, lags, or doesn't render completely, visitors will immediately lose their interest and leave the website. To prevent this from happening, your website's performance should be optimized very well. 

Performance optimization is a way to make, in this case, a website work as effectively as possible. Its goal is to make the content on your website load as fast as possible, without removing content. Performance optimization should always be a top priority while creating a website. 

## What different techniques are there to optimize your website's performance?

There are a lot of ways to optimize your website's performance. I give a various amount of ways to optimize your website. These performance optimizations were also used in projects made by me, during this Minor. Here are a couple of ways to optimize your website's performance:

- Code Minification

Code minification is a famous way to optimize the loading speed of your website. Basically, what code minification does, is removing unnecessary characters from your code without changing its functionality. Unnecessary characters include characters like spaces and new lines. Removing these characters will cause a faster loading speed, because the code is all on one line. Code minification reduces the size of the source code. This results in a faster transitioning speed from the server to the client. 

To minify your code, you can use a JavaScript tool named uglify.js. Here is an example I used in a project: 
```
gulp.src('public/js/*.js')
        .pipe(uglify())
        .pipe(gulp.dest('public/dist'))
```

The .pipe() function chains multiple tasks together. In this case, it 'uglifies' every '.js' file in the public folder.

- Lazy Loading

Lazy loading is an easy way to optimize your performance. When you're using lazy loading, the images on your page render when you're scrolling down. Instead of rendering it all at once, it renders when you're scrolling by the specific image. I used lazy loading in my project which had a lot of images in it, and it saved a lot of loading time.
To implement the lazy loading feature in your code, just type the following into the <img> tag in your HTML file:
```
<img loading=lazy>
```
To see a visual representation of lazy loading, here's a picture that explains it:
<br>
![](https://ottball.com/content/images/2020/06/image-5-min.png)

- Compression

In my project, I also used compression to optimize the performance of my website. Compression decreases the downloadable amount of data that’s served to users. For example; when you're visiting a website with files that aren't compressed, the full size of the files will be downloaded by your computer. If the files are using compression, the compressed files will load faster, and will use less bandwidth while downloading.
To see how to implement compression, read the next steps:

1. Install the npm compression package by entering the following command in your terminal:
```
npm install compression
```

2. Require the installed package by the following code line:
```
const compression = require('compression');
```

3. To compress the files, type the following code into your JS file:
```
app.use(compression({
	level: 9
}))
```

* Notice the 'level' option in the code; A higher level will result in better compression, but will take longer to complete. A lower level will result in less compression, but will be much faster. There is a maximum level of 12.


## How to test the result?
To see the results of your optimizations, you can generate a performance report by using, for example, Lighthouse. Lighthouse is a Google Chrome tool for improving the performance, quality, and correctness of your website by generating a report of it. To do this, open up Chrome DevTools with Ctrl + Shift + I, and open up the tab of Lighthouse. Generate a report, wait, and you'll see statistics of your website's performance and accessibility. The report gives feedback on what you can change to make the performance even more better. Keep in mind, how higher the performance of your website, how more happy visitors! 😀

## Sources

Wikipedia contributors. (2021, 7 mei). Minification (programming). Wikipedia. https://en.wikipedia.org/wiki/Minification_(programming)
<br><br>
[Lazy Loading]. (z.d.). Lazy Loading. https://ottball.com/content/images/2020/06/image-5-min.png
<br><br>
Chu, C. (2021, 22 maart). Getting Started with Compression in Node.js. DigitalOcean. https://www.digitalocean.com/community/tutorials/nodejs-compression
<br><br>
npm: compression. (2019, 18 maart). Npm. https://www.npmjs.com/package/compression
<br><br>