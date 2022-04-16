Welcome to the JavaScript-TypeScript wiki!


for loop. for in vs for of loop,

Need to push some items to array? Then use for loop.
ex: const arr = [];
    for (let index = 0; index < 5; index++) {
      arr.push(index + 100);
    }

If we want to iterate through array and get index. use for in loop.
ex:  for (const index in newArray) {
      console.log('index for in: ' + index);
    }


If we want to iterate and get value, use for of:
 for (const index of newArray) {
      console.log('using for in: ' + index);
    }



