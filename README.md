# Como gerar chaves e assinar arquivos com OpenSSL 🔑🔑

Assinar um documento digitalmente com um certificado digital pode parecer difícil, mas, na prática, é bem simples.

Certificados digitais usados em TLS são conhecidos por autenticar a identidade de sites e proteger a comunicação na internet. Sua adoção foi fundamental para aumentar a segurança do HTTP, já que a ausência de criptografia deixava — e ainda deixa, em conexões sem proteção — o tráfego exposto.

Assim, o HTTPS passou a ser utilizado como a versão segura do HTTP. Nesse caso, o “S” significa Secure, indicando que a comunicação é protegida por TLS.

Porém, o uso de certificados digitais não se limita ao HTTPS. Eles também podem ser usados para assinar digitalmente documentos, desde que sejam apropriados para essa finalidade.

Com ferramentas como o OpenSSL, qualquer pessoa pode gerar um par de chaves pública e privada e usá-las para assinar arquivos digitalmente. No entanto, para que essa assinatura seja associada de forma confiável a uma identidade e reconhecida por terceiros, normalmente é necessário um certificado digital emitido por uma autoridade certificadora.

## Parte prática
### Antes de mais nada, certifique-se de que o OpenSSL está devidamente instalado:
Abra o terminal bash:
```
openssl version
```
Ele deve retornar algo como:
"OpenSSL 3.5.5 27 Jan 2026 (Library: OpenSSL 3.5.5 27 Jan 2026)"

Se por algum motivo, não estiver instalado rode o seguinte comando:
```
sudo apt update
sudo apt install openssl
```
Ou o comando equivalente para sua distribuição Linux como Fedora/CentOs, que será:
```
sudo dnf install openssl
```
---
## Criando as chaves e assinando:
### 1. Crie a chave privada
No terminal digite o seguinte comando: 
```
openssl genpkey -algorithm RSA -out <chave_privada>.pem
```

- openssl: chama o toolkit OpenSSL

- genpkey: gera uma chave privada

- -algorithm RSA: define o algoritmo da chave, neste caso RSA

- -out: informa o arquivo de saída

- .pem: formato comum para chaves e certificados

Se quiser especificar o tamanho da chave, adicione o argumento abaixo antes de -out::
```
-pkeyopt rsa_keygen_bits:2048
```
- pkeyopt = public key option
- rsa_keygen_bits = define o tamanho da chave RSA em bits
- 2048 = a chave terá 2048 bits

Então seria:
```
openssl genpkey -algorithm RSA -pkeyopt rsa_keygen_bits:2048 -out <chave_privada>.pem
```
Após digitar o comando, se tudo ocorreu como deveria, algo semelhante a isto aparecerá no terminal:
```
.....+++++++++++++++++++++++++++++++++++++++*..+.............+..
```
Você pode verificar sua chave com ```cat```, que te retornará uma saída semelhante a esta:
```
-----BEGIN PRIVATE KEY-----
MIIEvQIBADANBgkqhkiG9w0BAQE
-----END PRIVATE KEY-----
```
*Importante:* este é apenas um exemplo!
---
### 2. Extraia a chave pública:
*Importante:* após ```-in``` você deve inserir a chave privada que criou no passo anterior ```<chave_privada>.pem```, atente-se para não criar outra!
```
openssl pkey -in <chave_privada>.pem -pubout -out <chave_publica>.pem
```
Se nada aparecer, tudo ocorreu como deveria.
Lembre-se que você pode verificar a chave com o comando ```cat``` como no passo anterior!
---
### 3. Assine o documento com SHA-256:
*Importante: * após ```-out```, dê o nome da sua assinatura, neste exemplo irei utilizar "assinatura".bin
```
openssl dgst -sha256 -sign <chave_privada>.pem -out assinatura.bin <meu_documento>.txt
```
Novamente, se nada aparecer, tudo ocorreu como deveria.
Se quiser ter certeza utilize o ```cat``` para visualizar a sua assinatura:
```
cat assinatura.bin
```
O que vai te retornar uma sequencia de caracteres semelhante a esta:
```
_'�+�g�"���Q��a�@���c]xv�-5(Sl��8%Et~��>��;o��D
```
Porém uma forma melhor de ler binário é utilizando o XXD.
Você pode instalar usando:
```
sudo apt install xxd
```
Ao rodar:
```
xxd assinatura.bin | head
```
O retorno será algo como:
```
00000000: 5f27 ae2b 8867 9722 80e3 b851 a014 c661  _'.+.g."...Q...a
00000010: bd40 baa3 b963 5d78 7607 a72d 3528 536c  .@...c]xv..-5(Sl
00000020: aff1 1438 1b9b 14cc f8e7 2973 2545 747e  ...8......)s%Et~
00000030: c289 dfed 3e15 03ba bf3b 6ff5 ef44 100b  ....>....;o..D..
00000040: 60fb 1191 6249 0373 bb6a df9a d7be de53  `...bI.s.j.....S
00000050: bbf3 19fc a214 4ab1 a1cd 251e 8474 2aa1  ......J...%..t*.
```
---
### 4. Verifique a assinatura utilizando a chave pública:
```
openssl dgst -sha256 -verify <chave_publica>.pem -signature assinatura.bin <meu_documento>.txt
```
---
## A saída esperada é:
```
Verified OK
```
---
### 5. Altere o documento e verifique novamente
Abra o arquivo criado, vou utilizar meu exemplo anterior de "meu_documennto.txt", em um editor de texto, pode ser qualquer um, ou até mesmo dentro do terminal, como o próprio nano.
Altere qualquer coisa no texto, como um simples ".".

Então, rode novamente o comando da etapa 4.
E note que, ao ter o conteúdo do arquivo modificado, a verificação deverá falhar.

```
Verification failure
```
E talvez uma mensagem de erro de "bad signature".

Com isto, você pode verificar as assinaturas e sua integridade.
---
### No fim das contas, assinatura digital não é mágica, é criptografia aplicada de forma inteligente.
👉 [Acesse a documentação do OpenSSL](https://docs.openssl.org/3.2/man1/)
