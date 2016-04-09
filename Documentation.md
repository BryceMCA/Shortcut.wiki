``# Documentation
Not much here yet. Check back for updates!

    canvas.log(data[, data])
        prints data to the canvas


    Array.prototype.each 
        loops through an array using the fastest loop: a reverse while loop
        used like this:
            ```var a = [0, 1, 2];`
            `a.each(function (index, element) {`
                `canvas.log('a[' + index + ']:', element);`
                `// logs`
                `// a[0]: 0`
                `// a[1]: 1`
                `// a[2]: 2`
            `});```
        