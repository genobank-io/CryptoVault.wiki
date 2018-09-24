__Transactions__

 * __Motivation__. 
  
   We are inspired by the operation of [Bitcoin](https://bitcoin.org/es/) 
and its concepts, this case we find adapt the *Transaction* concept in the work flow in [Genobank](https://www.genobank.io) when genomic data is transferred in the [Wallet](https://genobank-io.github.io/wallet/) and stored in the [CryptoVault](https://github.com/genobank-io/CryptoVault) blockchain. 

 * __Definition__.
   
   Suppose I create [my keys](https://github.com/genobank-io/wallet/wiki/Create-new-keys) from to *Genobank Wallet* for saved my genome data in CryptoVault for then transfer them. When this happens in the *Genobank Wallet* a [new genomic](https://github.com/genobank-io/wallet/wiki/Create-a-new-genomic) is create and in the CryptoVault a *initial transaction* is created. 

   A __initial transaction__ is defined as a element that contains the follows fields: 
*output*, *validate*, *hash id*  and *hash before*.
   * *Output*  
     This field contains:
      * *Data:* They are the genomic data of who creates an initial transaction.
      * *Public key:* Is the public key of a user who created this transaction. 
      * *Signature:* Is a cryptographic method for verify the authenticity that genomic data is valid. 
      * *Readable:* It is a boolean value to know if you can or can not read the genomic data, this case is always are True, because it is an initial transaction. 
     * *Validate*  
     It is a method with boolean value and verify if the signature from the *Output* is valid, i.e, we verify if the genomic data arrived without alterations from the *Genobank Wallet*.
   * *Hash id*  
     This field are the result of apply the SHA-256 method to *Output*, and is also id for dates. 
   * *Previous hash*  
     This value is equal to zero because it is an initial transaction.
   
     ![codecogseqn](https://user-images.githubusercontent.com/28746720/43654754-f1f328fa-9711-11e8-9d22-2aed2acf1bf4.png) 

     *Structure of a initial transaction* 

     __Remark__   
     This fields *Readable*, *Validate*, *Hash id* and *Previous hash* are created in CryptoVault and the fields *data*, *public key* and *signature* are created in the Genobank Wallet.   
         
     Now that i have an initial transaction, I would like transfer my genomic data, define a __transacción__ as an element that contains an *input*, *output*, *validate*, *hash id* and *previous hash*.  
  
     As we can note, we only add the concept of *input* to the definition of initial transaction, explain that it does the new concept and how the existing ones change. 

     * *Input*  
       This field contains:
         * *Hash:* This value is the hash id from *output* value in the previous transaction. 
         * *Readable:* This value is the antonym value from readable in output the previous transaction.    
     * *Output*    
         * *Data:* They are the genomic data to transfer.
         * *Public key:* It is the public key of who receives the transaction. 
         * *Signature:* Is a cryptographic method for verify the authenticity that genomic data is valid. 
         * *Readable:* It is a boolean value to know if you can or can not read the genomic data, is True if the field validate is valid, in other case is False.
     * *Validate*  
       It is a method with boolean value and verify if the signature from the *Output* is valid, we make the following form:
        * With the *hash* of *input* we look for a  *hash id* of a transaction;
        * If exist a *hash id* we get the *public key* of the *output* this transaction, in other case is False;
        * The verification of the signature is made with said public key to obtain true or false.
      * *Hash id*  
        This field are the result of apply the SHA-256 method to *Output*, and is also id for dates. 
      * *Previous hash*  
     This value is equal to *hash id* of before transaction.      
   
     ![codecogseqn 1](https://user-images.githubusercontent.com/28746720/43655114-49469afa-9713-11e8-860b-b3b38ed6b9cc.png)

     *Behavior of a initial transaction with a transaction*      
    
   Finally, the following table compares the concepts used in CryptoVault and Bitcoin, a way to know if the reader knows bitcoin can associate them.
   
     Bitcoin       | CryptoVault
    :-------------:|:-------------:
    Script input   | Input
    Script output  | Output
    Spent          | Readable   
  
 * __Behavior of transactions.__

   You have that the transactions are contained in blocks and the relationship that exists between them is one to many, that is, a block can be many transactions, but a transaction can not be two blocks.

   What happens in CryptoVault when a transaction occurs?

   * It is verified that the signature of the encrypted payload is the correct one, with the public key of the person who makes the transaction. If the signature is valid, the transaction is valid, otherwise not.
   * A *proof of work* is performed by the algorithm [Hashcash](http://blog.prescrypto.com/2018/04/27/recetas-electronicas-y-bitcoin/)<sup>[1](#nota1)</sup>[In Spanish]
   * _Hashcash_ valid:
      * A block is created with all previous transactions valid or invalid, as in bitcoin
   * _Hashcash_ invalid :
      * It is waiting for a new transaction to try the *proof of work*
   
    ![diagrama de flujo rxchain 1](https://user-images.githubusercontent.com/28746720/43290358-7ad86d3a-90f3-11e8-81c1-3f478f926f14.png)
    Flow diagram of a transaction (TX) in CryptoVault.
 
    <sup name="nota1">1</sup> In the [Prescrypto](https://www.prescrypto.com/) blog it is explained the *Proof of Work*.
 
 * __Funcionamiento.__

   We will explain the operation of the transactions, counting the following user stories, referring to an initial transaction and a transaction respectively, for this keep in mind the following diagram;
   
   ![codecogseqn](https://user-images.githubusercontent.com/28746720/43244447-4717e058-9070-11e8-955b-5a95b7018362.png)

   *History of genomic data transactions*
   
   1. Mariano has data that he wants to keep in CryptoVault, in doing so he is creating an initial transaction, then it happens        
   
      * Genobank Wallet. 
         * Mariano enters the Genobank Wallet with your keys; 
         * Encrypt the data with your public key;
         * Sign the encrypted payload<sup>[2](#nota2)</sup> with private key.
      * CryptoVault.    
         * The signature of the encrypted *payload* is checked, in the field * validate*;
         * The value of the *readable* field is added to the output; 
         * The *hash id* of the transaction is calculated;
         * The value of zero is assigned to the *previous hash*;          
         * The *proof of work* is done;
         * Whether or not a block is created in CryptoVault.
       
       *Remark*  
       In the image of "Behavior of an initial transaction with a transaction in Back-End", it is necessary that in this case the private key of Mariano corresponds to the * public key<sub>rx<sub>0</sub></sub>*.
 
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