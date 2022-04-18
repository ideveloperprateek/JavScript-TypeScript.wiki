function isPositive(value: number, index: number, array: number[]) {
    console.log(value, index, index === 1 ? array : NaN)
    return value > 0;
}

// console.log([112, -52].filter(isPositive))

// console.log([34, -45, 78].filter((value, index, number) => value > 0));


function isGreaterthanEighthy(element: number) {
    console.log(element)
  return element > 90;
}
console.log(([11, 89, 23, 7, 98].every(isGreaterthanEighthy)));


var myArray = ['a', 1, 'a', 2, '1'];

let unique = [...new Set(myArray)];

myArray.splice

console.log(unique);

