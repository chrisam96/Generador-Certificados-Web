# GENERADOR DE CERTIFICADOS & PRIVATE KEYS (WEB): Java 21 + BouncyCastle + JUnit 5
Aplicación de escritorio cuyo propósito es servir de herramienta criptográfica local (y demostración de codificación) en la generación de **_certificados X.509_** incluyendo el par de **_llaves privada_** y pública (KeyPair). 

La app trabaja con una variedad de **_algoritmos asímetricos ("RSA", "DSA", "EC", "Ed25519", "Ed448", "GOST" y "RSA-PSS"_** ) para el _certificado_, el tamaño de bits o curva inicializadora para el _par de llaves_ (**_KeyPair_**), así como el _algoritmo simetrico SHA o generación de curva_ para iniciar el objeto _firmante_ **_ContentSigner (JcaContentSignerBuilder)_** usando la librería de **BouncyCastle**.

Esta aplicación es autocontenida en un solo artefacto, es decir, en un solo ``.jar`` y cuya interfaz gráfica (GUI) esta hecha en _Java Swing_.

## Requisitos previos
Para su correcta ejecución de esta aplicación se debe tener con:
- JDK o JRE del Java 21 instalado.


## Ejecución
Para su ejecución, se debe ejecutar dentro del mismo directorio de la aplicación, se debe abrir la consola o terminal del sistema operativo y de acuerdo al formato del archivo de propiedades ejecutar:

``` sh
java -jar certificados-keys-1.jar
```

## Mapa mental usado como base del proyecto

En la imagen se muestra una investigación y su representación en un mapa mental dónde se describe las funcionalidades de la aplicaicón:

![alt text](imgs_readme/Certificados%20.cer%20y%20.key.drawio.png)

## Estructura del proyecto

La aplicación esta compuesta por tres partes siendo la GUI, la de la lógica y los tests de JUnit 5; las cuales integran las tecnologías y responsabilidades de:

- **Lógica**: Encargada del ensamble de la operaciones de lectura y escritura, del procesamiento de la información y la generación de los archivos, esta a su vez es dividida en:
    - **_Escritura_**: Esta parte se encarga de crear el _certificado X.509, la generación de pares de llaves (KeyPair)_ y exportar esos archivos en codificación _PEM_ o _DER_, con opción de cifrar la private key en formato _PKCS#8_.
    - **_Lectura_**: Se centra en cargar la información de un _certificado .cer_, una _clave pública (.pubkey / .key)_ y una _clave privada (.key),  que opcionalmente puede estar cifrada con contraseña_. Detecta automáticamente si las llaves están en formato _DER_ o _PEM_ y si la llave privada esta cifrada. También en el proceso se incluyen pruebas criptográficas para validar los archivos.
    - **_Utilidades_**: Aquí se emplean clases que albergan constantes, tablas y listas de datos, así como un Logger estpatico personalizado.

- **Tests**: Apartado creado para ejecutar pruebas y corrección de bugs del código de la lógica, empleando JUnit 5 principalmente y AssertJ.

- **GUI**: Capa de presentación gráfica para la interacción del usuario donde se emplean ventanas, diálogos (tipo _Modal_) y listeners de eventos.

## Caracterisitcas

### Tecnologías implementadas

La lista de librerías implementadas en el proyecto incluyen:
- Java 21 
- Bouncy Castle 1.80
- Java Swing
- JCalendar 1.4
- JavaFX 21.0.12 (para una futura migración desde Java Swing)-
- Librerías de testing:
    - JUnit 5
    - AssertJ
    - Mockito
    - TestFX (para testing en JavaFX)

### Generación (Escritura)

Para trabajar los archivos se empleo por una personaliación que permita elegir los algoritmos que se usarán además de dividir las tareas que constituyen el crear el paquete de archivos.

#### Tareas 

- Generar el cuerpo del Certificado o CSR
    - Crea el Distingished Name (DN) mediante objetos X509Name y los campos:
        - CN: Nombre del Titular
		- O: Organizacion
		- OU: Unidad Organizacional o subdivision de la organizacion
		- L: Ciudad o Localidad
		- ST: Estado o Provincia
		- C: Codigo de 2 letras del Pais
    - Genera el KeyPair:
        - Private Key:
            - No Cifrado (PKCS#8)
            - Cifrado:
                - PCKS#1 (Solo para RSA "clásico")
                - PCKS#8 con contraseña (Compatible con todos los algoritmos)
        - Public Key
    - Crea el objeto firmante ContentSigner a tráves de un JcaContentSignerBuilder y la Private Key.
- Genera el certificado con varios datos de entrada:
    - Distingished Name del titular
    - Distingished Name del emisor
    - Serial del certificado
    - Fecha de inicio y fin de vigencia
    - Integración de la Public Key
- **Ciframiento de la Private Key** (en caso de haberlo pedido) se tiene una variedad de: 
    - Algoritmos simétricos
        - Esquema MODERNO PBES2 / PBKFD2		
		    - AES
		        - AES_128_CBC
		        - AES_192_CBC
		        - AES_256_CBC		
            - 3DES
                - DES3_CBC
        - Esquema HISTORICO CLASICO PBE
            - DES
                - PBE_SHA1_2DES
		        - PBE_SHA1_3DES
            - RC2
                - PBE_SHA1_RC2_128
		        - PBE_SHA1_RC2_40
            - RC4
                - PBE_SHA1_RC4_128
		        - PBE_SHA1_RC4_40
    - Una contraseña
- Escribir los archivos
    - Codificados en
        - DER
        - PEM
    - Escritos mediante 
        - FileWriter -> JcaPEMWriter: En caso de PEM
        - FileOutputStream: En caso de DER
- (proximámente) Generacion de los CSR (Certificate Signing Request / Solicitud de Firma de Certificado)
    - Generación del archivo .csr
    - Trabajar con los SAN (Subjective Alternavite Names) para los CSR
        - Predeterminados:
            - DNS
            - IP
            - Email
            - URI
            - DirectoryName
            - RegisteredID
            - otherName
        - Personalizados:
            - OID
            - DERUTF8
            - ASN1Integer
            - ASN1Time
            - ASN1Enum
            - default (para personalizar un valor SAN)

#### Algoritmos empleados 

Para la gemeración del Certificado se puede elegir:
- RSA
- DSA
- EC
- Ed25519
- Ed448
- GOST
- RSA-PSS

Para inicializar el KeyPairGenerator (KPG) se utilizan ciertos parámetros nombrados de la siguiente forma:

- Param 1: tamClaveBits_o_curvaInit
- Param 2: tamSHA_o_genCurva
- Param 3: salt

Dichos nombres de los parametros fueron elaborados en base a la tabla
de abajo. En la primera columna van los algoritmos asímetricos que los emplean y las demás columnas son para saber si dicho algoritmo requiere 1, 2 o 3 parámetros. 

En cada columna de Param "X" viene el nombre que se le dió al dato 
(parametro) que requiere cada algoritmo.  

| ALGORITMO | Param 1 | Param 2 | Param 3 |
| :---: | :--- | :--- | :--- |
| RSA-PSS | Tamaño de Clave en BITS | Tamaño del Hash SHA | Salt |
| RSA | Tamaño de Clave en BITS | Tamaño del Hash SHA | |
| DSA | Tamaño de Clave en BITS | | |
| GOST | Curve Initial | Gen. de Curva | |
| EC | Curve Initial | | |
| Ed25519 | | | |
| Ed448 | | | |
 
Con base a lo anterior, los posibles tamaños de la clave (en bits) o curvas inicializadoras por cada algoritmo para el KeyPairGenerator son:

- Tamaños de Clave (en bitS)
    - RSA
        - 1024
        - 2048
        - 3072
        - 4096
        - 6144
        - 8192
    - RSA-PSS
        - 1024
        - 2048
        - 3072
        - 4096
        - 6144
        - 8192
    - DSA
        - 1024
        - 2048
        - 3072
- Curvas inicializadoras
    - EC (a tráves de ECGenParameterSpec)
        - Familia NIST o SECG
            - secp256r1 (P-256)	
            - secp384r1 (P-384)	
            - secp521r1 (P-521)	
        - Familia Brainpool
            - brainpoolP256r1
            - brainpoolP384r1
            - brainpoolP512r1
    - GOST (a tráves de ECNamedCurveGenParameterSpec)
        - Generación de Curva
            - ECGOST3410 
            -> cuyas Curvas Inicializadoras son:
                - GostR3410-2001-CryptoPro-A
                - GostR3410-2001-CryptoPro-B
                - GostR3410-2001-CryptoPro-c
            - ECGOST3410-2012 
            -> subdivida de acuerdo a una familia de bits
                - 256 
                -> cuyas Curvas Inicializadoras son:
                    - Tc26-Gost-3410-12-256-paramSetA
                    - Tc26-Gost-3410-12-256-paramSetB
                    - Tc26-Gost-3410-12-256-paramSetC
                    - Tc26-Gost-3410-12-256-paramSetD
                - 512 
                -> cuyas Curvas Inicializadoras son:
                    - Tc26-Gost-3410-12-512-paramSetA
                    - Tc26-Gost-3410-12-512-paramSetB
                    - Tc26-Gost-3410-12-512-paramSetC
- Sin tamaños de bits ni curvas inicializadoras
    - Ed25519
    - Ed448

Y con ello, para la creación del ContentSigner (que es el objeto firmante del certificado X.509), los posibles valores de inicialización de acuerdo a cada algoritmo son:

- Tamaños de Clave (en bits):
    - RSA
        - MD2
        - MD5
        - SHA-1
        - SHA-224
        - SHA-256
        - SHA-384
        - SHA-512
        - SHA-512/224
        - SHA-512/256
        - SHA3-224
        - SHA3-256
        - SHA3-384
        - SHA3-512
    - RSA-PSS
        - Se gestiona mediante un objeto PSSParameterSpec:
            - Hash principal (Tamaño del Hash SHA):
                - SHA-1
                - SHA-224
                - SHA-256
                - SHA-384
                - SHA-512
                - SHA-512/224
                - SHA-512/256
                - SHA3-224
                - SHA3-256
                - SHA3-384
                - SHA3-512
            - Algoritmo de Función de generación de máscara (MGF)
                - MGF1
            - Hash del tipo MGF1ParameterSpec:
                - SHA-1
                - SHA-224
                - SHA-256
                - SHA-384
                - SHA-512
                - SHA-512/224
                - SHA-512/256
                - SHA3-224
                - SHA3-256
                - SHA3-384
                - SHA3-512
            - Longitud de Salt
            - Trailer Field (siempre vale 1)
    - DSA
    -> para los tamaños de bits:
        - 1024 -> solo se permite:
            - SHA-1
        - 2048 -> solo se permite:
            - SHA-224
            - SHA-256
        - 3072 -> solo se permite:
            - SHA-256
- Familia EC
    - EC (ECDSA) 
    -> los algoritmos SHA
		- SHA1 -> aplican a los tamaños de bits de la curva inicializadora:
			- 112
            - 113
            - 128
            - 131
            - 160
            - 163
		- SHA224 -> aplican a los tamaños de bits de la curva inicializadora:
			- 192
            - 193
            - 224
            - 233
            - 239
        - SHA256 -> aplican a los tamaños de bits de la curva inicializadora:
			- 256
            - 283
		- SHA384 -> aplican a los tamaños de bits de la curva inicializadora:
            - 384
            - 409
        - SHA512 -> aplican a los tamaños de bits de la curva inicializadora:
			- 512
            - 521
            - 571
    - GOST (a tráves de ECNamedCurveGenParameterSpec)
        - Generación de Curva
            - ECGOST3410 
                -> GOST3411withECGOST3410
            - ECGOST3410-2012 
                -> suborganizada de acuerdo al tamaño de bits:
                - 256
                -> GOST3411-2012-256withECGOST3410-2012-256
                - 512
                -> GOST3411-2012-256WITHECGOST3410-2012-512
- Solo requiere pasar el nombre del algoritmo
    - Ed25519
    - Ed448

En caso de querer cifrar la private key (_PKCS#8 / PKCS#1_) se cuenta con una variedad de algoritmos simétricos que junto con una contraseña se emplean para dicho proceso:

- Esquema MODERNO PBES2 / PBKFD2
    - AES
        - AES_128_CBC
        - AES_192_CBC
        - AES_256_CBC
    - 3DES
        - DES3_CBC
- Esquema HISTORICO CLASICO PBE
    - DES
        - PBE_SHA1_2DES
        - PBE_SHA1_3DES
    - RC2
        - PBE_SHA1_RC2_128
        - PBE_SHA1_RC2_40
    - RC4
        - PBE_SHA1_RC4_128
        - PBE_SHA1_RC4_40


### Lectura y Validación

Para trabajar la lectura de los archivos se emplearon la validaciónde rutas de los archivos y cinco pruebas criptográficas para comprobar la integridad de los archivos entre sí.

#### Tareas 

- Validar la ruta de los archivos
- Leer el certificado y recuperar en una lista los objetos
	- 0: Se agrega el Certifcado - X509Certificate
	- 1: Algoritmo de Firma (String)
	- 2: Identificador OID del Algoritmo de Firma (String)
	- 3: Public Key (java.security.PublicKey)
	- 4: Algoritmo de Public Key (String)
	- 5: Sujeto Dueño del Certificado (javax.security.auth.x500.X500Principal)
	- 6: Sujeto Emisor del Certificado (javax.security.auth.x500.X500Principal)
	- 7: Fecha de Inicio de Validez (Date)
	- 8: Fecha de Fin de Vigencia (Date)
	- 9: Tipo de Certificado
- Leer la Private Key:
    - Se determina la codificación del archivo:
		- PEM: compatible con PEMParser
		- DER: ligado a las estructuras ASN.1
    - Se determina si esta cifrado o no intermanente:
        - No cifrado
        - Cifrado
            - PKCS#1: Solo RSA
            - PKCS#8: PrivateKeyInfo (todos los algoritmos asimetricos)
            - PKCS#8 (CIFRADO): EncryptedPrivateKeyInfo  (todos los algoritmos asimetricos)
- Leer la Public Key
- Ejecutar las pruebas criptográficas
- Integrar la private key y public key en la lista de archivos recuperados

#### Pruebas criptograficas

- Verificar vigencia del certificado (checkValidity)
- Correspondencia entre llave pública externa y la del certificado
- Correspondencia matemática entre llave privada y pública (firmando y verificando un texto de prueba).
- Correspondencia matemática entre llave privada y la llave pública integrada en el certificado (firmando y verificando un texto de prueba).
- Validez de la firma del certificado.


### Tests

Las pruebas son llevadas a cabo mediante tests unitarios que emplean las librerías/dependencias de:

- JUnit 5
    - Utiliza el plugin de "Apache Maven Surefire Plugin" como engine para ejecutar los tests
- AssertJ
- Mockito (incluido pero no implementado)

En las pruebas son exhaustivas en dónde se emplean _@ParameterizedTest_ y _@MethodSource_ para ejecutar la misma prueba con una variedad de parámetros proporcionados por un método fuente.

En ellas se testean cada método tanto de la escritura como lectura de los archivos cripotgráficos al mezclar todas las posibles combinaciones de **_algoritmos asímetricos del certificado, valores de inicialización para el key pair y los posibles valores del objeto firmante ContentSigner (JcaContentSignerBuilder)_** creando hasta 240 archivos en las pruebas más exhaustivas.

## Creditos
Yo, Christian Agüeros

## Pantallas

### Pantalla Inicial
![alt text](imgs_readme/image.png)

### Formulario para la generación de archivos
![alt text](imgs_readme/image-1.png)
![alt text](imgs_readme/image-2.png)
