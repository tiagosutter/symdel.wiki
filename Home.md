# symdel

Caso esteja a procura de instruções de como instalar visite a página: [Como fazer a instalação](https://github.com/tiagosutter/symdel/wiki/Instala%C3%A7%C3%A3o-como-toolbox)

## Declaração de vetores
As funções divergente e rotacional operam sobre vetores, por isso é importante saber declara-los no MATLAB e no Octave para o uso correto das funções.

Suponha o seguinte vetor

![vetor_exemplo](https://raw.githubusercontent.com/tiagosutter/symdel/master/img/vetor_exemplo.gif)

Para declarar o mesmo vetor no MATLAB pode ser utilizado umas das opções abaixo

`vetor = [2*x 3*y 4*z]   % Vetor linha`

`vetor = [2*x, 3*y, 4*z] % Vetor linha`

`vetor = [2*x; 3*y; 4*z] % Vetor coluna`

As posições do vetor representam as direções `x, y, z` respectivamente.
Para os propósitos das funções fornecidas por essa biblioteca a escolha de vetor linha ou vetor coluna é indiferente, ficando a critério do usuário.

## Mais links:

### [Como fazer a instalação](https://github.com/tiagosutter/symdel/wiki/Instala%C3%A7%C3%A3o-como-toolbox)

### [Como calcular o gradiente (_gradient_)](https://github.com/tiagosutter/symdel/wiki/Como-calcular-o-gradiente-(gradient))

### [Como calcular o divergente (_divergence_)](https://github.com/tiagosutter/symdel/wiki/Como-calcular-o-divergente-(divergence))

### [Como calcular o rotacional (_curl_)](https://github.com/tiagosutter/symdel/wiki/Como-calcular-o-rotacional-(curl))