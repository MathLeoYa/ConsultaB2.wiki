`import { from } from 'rxjs';`

`import { map } from 'rxjs/operators';`

// Creamos un Observable

`const source = from([1, 2, 3, 4, 5, 6, 7, 8, 9, 10]);`

// Aplicamos operador

`const modifiedSource = source.pipe(`
  `map(x => x * x)`
);

// Suscripcion al Observable

`modifiedSource.subscribe(value => console.log(value));`