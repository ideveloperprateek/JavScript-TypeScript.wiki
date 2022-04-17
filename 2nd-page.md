Lots of useful array methods: 

const numbers = [10, 20, 30, 40, 10, 40];

console.log(numbers.includes(20, 4))

console.log(numbers.some((value)=> value  === 10))
console.log(numbers.every((value)=> value  === 10))

// console.log(numbers.findIndex((x) => x === 4340))

// console.log(numbers.indexOf(10, 2));

// console.log(numbers.lastIndexOf(10))

const [first, second, ...third] = [...numbers]; //spread operator
// console.log(first, second, third);

const copy = [...numbers]; //to copy array

copy[0] = 455;
// console.log(copy, numbers)

//aray of numbers:array of scalars

//array of objects: array of refernces

const persons = [{ name: 'first', age: 23 }, { name: 'first', age: 18 }];


const findperson = persons.filter(({ name }) => name === 'first');

console.log(findperson)



const copypersons = [...persons]

copypersons[0] = { name: `don't know`, age: 15 }

// copypersons[0].name = "changed";

// console.log(persons, copypersons)


//jas is performant and light weight memory footprint.