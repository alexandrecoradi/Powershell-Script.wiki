<html>
<body>
<!--StartFragment--><h2 style="box-sizing: border-box; margin-top: 24px; margin-bottom: 16px; font-size: 1.5em; font-weight: 600; line-height: 1.25; padding-bottom: 0.3em; border-bottom: 1px solid var(--color-border-muted); color: rgb(201, 209, 217); font-family: -apple-system, BlinkMacSystemFont, &quot;Segoe UI&quot;, Helvetica, Arial, sans-serif, &quot;Apple Color Emoji&quot;, &quot;Segoe UI Emoji&quot;; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; background-color: rgb(13, 17, 23); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">Operadores de comparação</h2>

Operador | Descrição | Exemplo | Significado e Saída
-- | -- | -- | --
-lt | Menor que | $a –lt $b | A é menor que B? Booleano
-le | Menor ou igual | $a –le $b | A for menor ou igual a B? Booleano
-gt | Maior que | $a –gt $b | A é maior que B? Booleano
-ge | Maior ou igual | $a –ge $b | A é maior ou igual a B? Booleano
-eq | Igual | $a –eq $b | A é igua a B? Booleano
-ne | Não igual | $a –ne $b | A não é igual a B? Booleano
-like | Como | $a –like $b | A inclui um valor como B? Booleano
-notlike | Não como | $a –notlike $b | A não inclui um valor como B?
-contains | Contém | $a –contains $b | A está contido em B? Booleano
-notcontains | Não Contém | $a –notcontains $b | A não está contido em B? Booleano
-match | Coincide | $a –match $b | A coincide com B? Booleano
-notmatch | Não coincide | $a –notmatch $b | A não coincide com B? Booleano
-replace | Substitui | $a –replace $b,c$ | Se A possui strings de B substitua por C

<html>
<body>
<!--StartFragment--><h2 style="box-sizing: border-box; margin-top: 24px; margin-bottom: 16px; font-size: 1.5em; font-weight: 600; line-height: 1.25; padding-bottom: 0.3em; border-bottom: 1px solid var(--color-border-muted); color: rgb(201, 209, 217); font-family: -apple-system, BlinkMacSystemFont, &quot;Segoe UI&quot;, Helvetica, Arial, sans-serif, &quot;Apple Color Emoji&quot;, &quot;Segoe UI Emoji&quot;; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; background-color: rgb(13, 17, 23); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">Operadores Aritméticos</h2>

Operador | Descrição | Exemplo | Significado e Saída
-- | -- | -- | --
-+ | Adição | 2 + 2 | Retorna a soma
-/ | Divisão | 4 / 2 | Retorna a quociente
-% | Modulo | 5 % 2 | Retorna o resto da divisão
-* | Multiplicação | 7 * 8 | Retorna o produto
-- | Subtração | 7 -5 | Retorna a subtração
-- | Negação | -7 | Transforma o valor em negativo.

<h2 style="box-sizing: border-box; margin-top: 24px; margin-bottom: 16px; font-size: 1.5em; font-weight: 600; line-height: 1.25; padding-bottom: 0.3em; border-bottom: 1px solid var(--color-border-muted); color: rgb(201, 209, 217); font-family: -apple-system, BlinkMacSystemFont, &quot;Segoe UI&quot;, Helvetica, Arial, sans-serif, &quot;Apple Color Emoji&quot;, &quot;Segoe UI Emoji&quot;; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; background-color: rgb(13, 17, 23); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><a id="user-content-operadores-lógicos" class="anchor" href="https://github.com/danieldonda/PowerShell/wiki/Operadores-Condicionais-e-L%C3%B3gicos#operadores-l%C3%B3gicos" aria-hidden="true" style="box-sizing: border-box; background-color: transparent; color: var(--color-accent-fg); text-decoration: none; float: left; padding-right: 4px; margin-left: -20px; line-height: 1;"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M7.775 3.275a.75.75 0 001.06 1.06l1.25-1.25a2 2 0 112.83 2.83l-2.5 2.5a2 2 0 01-2.83 0 .75.75 0 00-1.06 1.06 3.5 3.5 0 004.95 0l2.5-2.5a3.5 3.5 0 00-4.95-4.95l-1.25 1.25zm-4.69 9.64a2 2 0 010-2.83l2.5-2.5a2 2 0 012.83 0 .75.75 0 001.06-1.06 3.5 3.5 0 00-4.95 0l-2.5 2.5a3.5 3.5 0 004.95 4.95l1.25-1.25a.75.75 0 00-1.06-1.06l-1.25 1.25a2 2 0 01-2.83 0z"></path></svg></a></h2><br class="Apple-interchange-newline"><!--EndFragment-->
</body>
</html>
<html>
<body>
<!--StartFragment--><h2 style="box-sizing: border-box; margin-top: 24px; margin-bottom: 16px; font-size: 1.5em; font-weight: 600; line-height: 1.25; padding-bottom: 0.3em; border-bottom: 1px solid var(--color-border-muted); color: rgb(201, 209, 217); font-family: -apple-system, BlinkMacSystemFont, &quot;Segoe UI&quot;, Helvetica, Arial, sans-serif, &quot;Apple Color Emoji&quot;, &quot;Segoe UI Emoji&quot;; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; background-color: rgb(13, 17, 23); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">Operadores Lógicos</h2><p style="box-sizing: border-box; margin-top: 0px; margin-bottom: 16px; color: rgb(201, 209, 217); font-family: -apple-system, BlinkMacSystemFont, &quot;Segoe UI&quot;, Helvetica, Arial, sans-serif, &quot;Apple Color Emoji&quot;, &quot;Segoe UI Emoji&quot;; font-size: 16px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; background-color: rgb(13, 17, 23); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">Os operados lógicos são amplamente utilizados em scripts.</p>

Operador | Descrição | Exemplo | Significado e Saída
-- | -- | -- | --
and | Operador lógico AND | $a –and $b | Verdade (1) se ambas as variáveis de entrada forem verdade
or | Operador lógico OR | $a –or $b | Verdade (1) se e somente se pelo menos uma das variáveis de entrada for verdade
not | Operador lógico NOT | $a –not $b | Negação (inverso) da variável atual
xor | Operador lógico XOR | $a –xor $b | Verdade (1) quando as variáveis assumirem valoresdiferentes entre si.

<!--EndFragment-->
</body>
</html>
<html>
<body>
<!--StartFragment--><h2 style="box-sizing: border-box; margin-top: 24px; margin-bottom: 16px; font-size: 1.5em; font-weight: 600; line-height: 1.25; padding-bottom: 0.3em; border-bottom: 1px solid var(--color-border-muted); color: rgb(201, 209, 217); font-family: -apple-system, BlinkMacSystemFont, &quot;Segoe UI&quot;, Helvetica, Arial, sans-serif, &quot;Apple Color Emoji&quot;, &quot;Segoe UI Emoji&quot;; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; background-color: rgb(13, 17, 23); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">Operadores de atribuição</h2><p style="box-sizing: border-box; margin-top: 0px; margin-bottom: 16px; color: rgb(201, 209, 217); font-family: -apple-system, BlinkMacSystemFont, &quot;Segoe UI&quot;, Helvetica, Arial, sans-serif, &quot;Apple Color Emoji&quot;, &quot;Segoe UI Emoji&quot;; font-size: 16px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; background-color: rgb(13, 17, 23); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">Os operadores de atribuição fornecem a capacidade de fazer operações numéricas atribuindo um ou mais valores as variáveis existentes.</p>

Operador | Descrição | Exemplo | Significado e Saída
-- | -- | -- | --
= | Atribui/Define/Compara valor | $a = 2 | $a =2
+= | Adiciona um valor | $a += $b | $a = $a + $b
-= | Subtrai um determinado valor | $a -= $b | $a = $a - $b
*= | Multiplica o valor | $a *= $b | $a = $a * $b
/= | Divide o valor | $a /= $b | $a = $a / $b
%= | Resultado da operação Modulo | $a %= $b | $a = $a % $b
++ | Incrementa em mais 1 | $a++ | $a = $a + 1
-- | Decresce em menos 1 | $a-- | $a = $a -1

<!--EndFragment-->
</body>
</html>

<!--EndFragment-->
</body>
</html>