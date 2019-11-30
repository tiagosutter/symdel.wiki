Lembrando que antes de utilizar as funções no Octave é necessário carregar o pacote symdel, utilizando `pkg load symdel`

Os símbolos podem ter qualquer nome, eles devem ser passados para a função `sym_gradient` no segundo argumento.
Então para o caso onde os símbolos usados para o sistema **esférico** são, por exemplo, `r`, `t` (ao invés de theta) e `fi` (ao invés de phi), a função deve ser chamada como `sym_gradient(V, [r t fi], 'spherical')`

> Embora a escolha de nomes das variáveis seja algo pessoal é recomendável a utilização de nomes que façam sentido.

## Em coordenadas cartesianas
```Matlab
% Declaração de símbolos
syms x y z

% Campo escalar
f = 3*x + 2*y + z;

% Calulo do gradiente, armazenado na variável grad
grad = sym_gradient(f, [x y z], 'cartesian')
```

## Em coordenadas cilíndricas
```Matlab
% Declaração de símbolos
syms rho phi z

% Campo escalar
V = rho^2 + cos(phi);

% Calulo do gradiente, armazenado na variável grad
grad = sym_gradient(V, [rho phi z], 'cylindrical')
```

## Em coordenadas esféricas
```Matlab
% Declaração de símbolos
syms r theta phi

% Campo escalar
V = r^(1/2);

% Calulo do gradiente, armazenado na variável grad
grad = sym_gradient(V, [r theta phi], 'spherical')
```