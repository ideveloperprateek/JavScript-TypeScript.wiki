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

const shark: IShark = {
      species: 'great white',
      color: 'white',
      numberOfTeeth: Infinity,
    };

    for (const key in shark) {
      console.log(shark[key as keyof IShark]);
    }

    for (const value in shark) {
      console.log(`For of shark: ${value}`);
    }

    const arr = [];
    for (let index = 0; index < 5; index++) {
      arr.push(index + 100);
    }

    const newArray = [10, 20, 40, 50, 55];

    newArray.forEach((value, index, array) => {
      console.log(index, value, array);
    });

    // for (let index = 0; index < arr.length; index++) {
    //   console.log(arr[index]);
    // }

    // for (const index of newArray) {
    //   console.log('using for in: ' + index);
    // }
    // console.log(newArray);
    for (const id of newArray) {
      console.log(await this.getById(id.toString()));
    }

    newArray.forEach(async (value) => {
      console.log(await this.getById(value.toString()));
    });


 getById(id: string) {
    return new Promise((resolve) => {
      setTimeout(() => {
        resolve(`Id is; ${id}`);
      }, 100);
    });
  }