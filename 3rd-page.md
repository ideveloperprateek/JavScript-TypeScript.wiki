const numbers = [10, 20, 30, 40, 50];

// console.log(numbers.filter((x) => x > 20));

const persons = [{ name: 'john', age: 16 }, { name: 'scott', age: 22 }, { name: 'jacob', age: 9 }];

const newarray = persons.filter(({ name }) => name.startsWith('j'));

newarray[0] = { name: "newname", age: 15 }

console.log(newarray, persons);


console.log(numbers.slice(0, 3))