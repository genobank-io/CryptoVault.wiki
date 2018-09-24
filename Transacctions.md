__Transacciones__

 * __Motivación__. 
  
   Nos inspiramos en el funcionamiento de [Bitcoin](https://bitcoin.org/es/) y sus conceptos, es este caso se busca adaptar el concepto de *Transacción* en el flujo de *data* que son prescriptas en [Prescrypto](https://www.prescrypto.com/) y guardadas en la blockchain [RxChain](https://www.rxchain.pro/).

 * __Definición__.
   
   Para comenzar supongamos que yo quiero guardar mis datos en RxChain para después transferirlos, al hacer esto   se define una __transacción inicial__ en RxChain, que es un elemento que contiene un *output*, *validate*, *hash id* y  *hash before*, pero no contiene un *input*.
   * *Output*  
     Es compuesto en el front-end por los campos *data*, *public key* de quien recibe la data, una *signature* con la *private key* de quien envía la data. Además se completa en el back-end con el campo *readable* igual a True.
   * *Validate*  
     Este campo es de tipo booleano, y comprueba si la *signature* del *Output* es True o False, es decir verificamos que la *data* llego sin modificaciones desde el front-end.
   * *Hash id*  
     Este campo aplica un hash con el método sha-256 a toda la información del *Output*, ademas de ser un id para dichos datos.   
   * *Previous hash*  
     Este campo es igual a cero, por ser un transacción inicial.
   
      ![codecogseqn](https://user-images.githubusercontent.com/28746720/43654754-f1f328fa-9711-11e8-9d22-2aed2acf1bf4.png)

      *Composición de una transacción inicial*  

   __Observación.__  
   El campo *readable* es el indicador para saber si el usuario puede o no transferir los datos.   
         
   Ahora que ya tengo una transacción inicial, me gustaría transferir mis datos, entonces se define una __transacción__ como un elemento que contiene un *input*, *output*, *validate*, *hash id* y *previous hash*.  
  
   Como podemos notar solo agregamos el concepto de *input* a la definición de transacción inicial, expliquemos que hace el concepto nuevo y como cambian los existentes.  

   * *Input*  
     Esta compuesto por un *hash* que apunta a los datos que forman parte del output de la transacción anterior, mediante su *hash id* y cambia el valor de *readable* a False.  
   * *Output*    
     Es compuesto en el front-end por los campos *data*, *public key* de quien recibe los datos, una *signature* con la *private key* de quien envía los datos. Además se completa en el back-end con el campo *readable* igual a True.
   * *Validate*  
     Es una función que valida la transacción y lo hace de la siguien te forma: 
      * Con el *hash* del input buscamos si coincide con algún *hash id* de una transacción;
      * Se obtiene la *public key* del *output* de esa transacción;
      * Se hace la verificación de la signature con dicha llave pública.
         * True:  
           Quiere decir que el usuario si es el último dueño de los datos, la transferencia es válida.
         * False:  
           Quiere decir que el usuario no es el último dueño de los datos, la transferencia no es válida.
   * *Hash id*  
     Este campo aplica un hash con el método sha-256 a toda la información del *Input* y *Output*, además de ser un id para dichos datos.
   * *Previous hash*  
     Este campo toma el valor del *hash id* de la transacción anterior.      
   
     ![codecogseqn 1](https://user-images.githubusercontent.com/28746720/43655114-49469afa-9713-11e8-860b-b3b38ed6b9cc.png)

     *Comportamiento de una transacción inicial con una transacción en Back-End*
   
    Al contener recetas una transacción, entonces se tiene que la relación que existe entre ellos es de muchos a muchos, es decir, una receta puede tener más de una transacción y una transacción puede tener más de una receta.      
      
   Por último en la tabla siguiente se comparan los conceptos utilizados en RxChain y en Bitcoin, a manera de que si el lector conoce bitcoin pueda asociarlos.
   
     Bitcoin       | RxChain
    :-------------:|:-------------:
    Script input   | Input
    Script output  | Output
    Spent          | Readable   
  
 * __Comportamiento de las transacciones en Back-End.__
   
   Se tiene que las transacciones están contenidas en bloques y la relación que existen entre ellos es de uno a muchos, es decir, un bloque puede tener muchas transacciones, pero una transacción no puede tener dos bloques.

   Ahora describimos lo que ocurre en RxChain cuando se genera una transacción:

   * Se comprueba que la firma del payload encriptado sea el correcto, con la llave pública de quien realiza la transaación. En caso de ser válida la firma, es valida la transacción, de caso contrario no.
   * Se realiza una *proof of work* mediante el algoritmo [Hashcash](http://blog.prescrypto.com/2018/04/27/recetas-electronicas-y-bitcoin/)<sup>[1](#nota1)</sup>
   * Si el _hashcash_:
      * Es válido, se crea un bloque con todas las transacciones anteriores válidas o no válidas  
      * Es invalido, se queda en espera de una nueva transaccion para volver a intentar el *proof of work*
   
    ![diagrama de flujo rxchain 1](https://user-images.githubusercontent.com/28746720/43290358-7ad86d3a-90f3-11e8-81c1-3f478f926f14.png)
    Diagrama de flujo de una transacción (TX) en RxChain.
 
    <sup name="nota1">1</sup> En nuestro blog explicamos como funciona el *Proof of Work* en Prescrypto.
 
 * __Funcionamiento.__

   Explicaremos en funcionamiento de las transacciones, contando las siguientes historias de usuario, haciendo referencia a una transacción inicial y una transacción respectivamente, para esto tenga presente el diagrama siguiente;
   
   ![codecogseqn](https://user-images.githubusercontent.com/28746720/43244447-4717e058-9070-11e8-955b-5a95b7018362.png)

   *Historial de transacciones de un receta*
   
   1. Mariano tiene datos que quiere guardar en RxChain, al hacerlo él esta creando una transacción inicial, entonces ocurre:        
   
      * En Front-End. 
         * Mariano ingresa a una Wallet con sus llave pública y privada; 
         * Encripta los datos con su llave pública;
         * Firma el payload<sup>[2](#nota2)</sup> encriptado con su llave privada.
      * En Back-End.    
         * Se comprueba la firma del *payload* encriptado, en el campo *validate*;
         * Se agrega el valor del campo *readable* en el output; 
         * Se calcula el *hash id* de la transacción;
         * Se asigna el valor de cero al *previous hash*;          
         * Se realiza la *proof of work*;
         * Se crea o no un block en RxChain.
       
       *Observación*  
       En la imagen del "Comportamiento de una transacción inicial con una transacción en Back-End", se tiene que en este caso la llave privada de Mariano le corresponde la *public key<sub>rx<sub>0</sub></sub>*.
 
   2. Ahora que Mariano tiene sus datos en RxChain, quiere compartirlos con César, pues él esta esa interesado en sus datos; Mariano el acepta transferir sus datos (a cambio puede recibe un pago con una criptomoneda); en este caso se tiene que se hace una transacción, entonces ocurre:       
   
      * En Front-End
         * Mariano ingresa a una Wallet con sus llaves públicas y privadas;
         * Mariano recibe un lista de todas las transacciones a las que ha participado; 
         * Mariano consulta sus transacciones tiene con readable true y la selecciona;
         * Se decriptan los datos con la llave privada de Mariano: 
         * Se encriptan los datos con la llave pública de César;
         * Se firma el *payload* encriptado con la llave privada de Mariano.
      * En Back-End
         * Se comprueba la firma del *payload* encriptado, descripto en la definición de transacción;
         * Se agrega el valor del campo *readable* en el output; 
         * Se calcula el *hash id* de la transacción;
         * Se asigna el valor correspondiente al *previous hash*, es decir, el valor del *hash id* de la Tx<sub>0</sub>;          
         * Se realiza la *proof of work*;
         * Se crea o no un block en RxChain.    
         
      *Observación*  
       En la imagen del "Comportamiento de una transacción inicial con una transacción en Back-End", se tiene que en este caso la llave privada de Mariano le corresponde la *public key<sub>rx<sub>0</sub></sub>* y a César le corresponde la *public key<sub>rx<sub>1</sub></sub>*.

       Además Notemos que los datos para Mariano ahora tiene *readable* igual a False, por lo tanto Mariano no puede volverla a transferir y tampoco puede acceder a ellos; ya que ahora César es el dueño de los datos por que los datos estan encriptados con su llave pública.
      
      <sup name="nota2">2</sup> Diremos que el payload son los componentes del output generados en el back-end