## First Citizen Functions:
Son funciones que pueden ser:
1. asignadas a variables...
2. enviadas como parámetros de otra función...
3. asignarse como propiedad de un objeto...
4. _y retornadas como función.(?)_

**Ejemplo:**
```js
//1. función asignada a variable:
var f = function(a,b){
  return a + b;
}

//2. función enviada como parámetro:
console.log(f(40, 2)); //42

//3. función como propiedad de un objeto:
var calculator = {
  sum: function(a,b){
    return a+b;
  }
}
```



## Callbacks: 
Funciones que son invocadas para propagar el resultado de una operación cuando es completada. A este estilo es llamado **Continuation Passyng Style (CPS)**.

JS es una gran lenguaje para representar callbacks por las llamadas _first citizen functions_ 