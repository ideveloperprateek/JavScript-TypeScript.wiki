const numbers = [10, 20, -30, 40, 50, 60]


// console.log(numbers.filter((x) => x > 0).map((value) => `Value is: ${value}`))


// console.log(Array.from(numbers, x => x * 8))

// console.log(numbers);


const persons = [{ name: 'name', age: 8 }, { name: 'typeScripE', age: 9 }];

console.log(persons.filter(({ name }) => name.toLowerCase().endsWith('e')))

const deep = [[10, 20], [30, 40, [40, [4]]]];

console.log(deep.flat(1))




