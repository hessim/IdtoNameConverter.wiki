Extrator de IDs/Names de Itens do Tibia - Formatos Aceitos
Formatos de Entrada Suportados
O sistema processa automaticamente estes formatos:

1. ID Numérico
Copy
2160
2152
32979
2. Nome do Item
Copy
crystal coin
Platinum Coin
3. Formato XML
xml
Copy
<item id="" chance="10000"/><!-- book page -->
<item id="2160" chance="5000"/>
Run HTML
4. Formato Lua
lua
Copy
[] = {value = 250}, -- Dark Bell
[30276] = {value = 8000},
Formatos de Saída
Padrão Principal
Copy
2160 -- Crystal Coin
(ID não encontrado) -- Dark Sbell
Para XML
xml
Copy
<item id="2160" chance="10000"/><!-- Crystal Coin -->
Run HTML
Para Lua
lua
Copy
[2160] = {value = 250}, -- Crystal Coin
Funcionalidades Especiais
Correção de Nomes:
Dark Sbell → 32981 -- Dark Bell

Itens Duplicados:
Mostra popup para seleção quando encontra múltiplos IDs

Padronização:
crystal coin → 2160 -- Crystal Coin

Limitações
Máximo de 1000 linhas no resultado

Arquivo XML limitado a 30MB

Requer estrutura válida de items.xml

Exemplo Completo
Entrada:

lua
Copy
[] = {value = 250}, -- Dark Bell
crystal coin
<item id="" chance="10000"/><!-- book -->
Saída:

lua
Copy
[32981] = {value = 250}, -- Dark Bell
2160 -- Crystal Coin
<item id="1955" chance="10000"/><!-- Book Page -->
