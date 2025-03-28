<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Documentação - Extrator de IDs/Names de Itens do Tibia</title>
    <style>
        body {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            line-height: 1.6;
            color: #333;
            max-width: 900px;
            margin: 0 auto;
            padding: 20px;
        }
        h1, h2, h3 {
            color: #2c3e50;
            margin-top: 24px;
            margin-bottom: 16px;
        }
        h1 {
            border-bottom: 1px solid #eaecef;
            padding-bottom: 10px;
        }
        h2 {
            border-bottom: 1px solid #eaecef;
            padding-bottom: 8px;
        }
        pre {
            background-color: #f6f8fa;
            border-radius: 6px;
            padding: 16px;
            overflow: auto;
            line-height: 1.45;
        }
        code {
            font-family: 'SFMono-Regular', Consolas, 'Liberation Mono', Menlo, monospace;
            background-color: rgba(27,31,35,.05);
            border-radius: 3px;
            padding: 0.2em 0.4em;
            font-size: 85%;
        }
        table {
            border-collapse: collapse;
            width: 100%;
            margin-bottom: 16px;
        }
        th, td {
            border: 1px solid #dfe2e5;
            padding: 6px 13px;
        }
        th {
            background-color: #f6f8fa;
        }
        .note {
            background-color: #e7f5ff;
            border-left: 4px solid #4dabf7;
            padding: 12px;
            margin: 16px 0;
            border-radius: 3px;
        }
    </style>
</head>
<body>
    <h1>Documentação - Extrator de IDs/Names de Itens do Tibia</h1>

    <h2>1. Formatos de Entrada Aceitos</h2>
    <p>O sistema reconhece automaticamente os seguintes formatos na lista de itens:</p>

    <h3>1.1. Apenas ID do Item</h3>
    <pre><code>2160
2152
32979</code></pre>

    <h3>1.2. Apenas Nome do Item (case insensitive)</h3>
    <pre><code>crystal coin
Platinum Coin
Rainbow Necklace</code></pre>

    <h3>1.3. Formato XML com ID Vazio</h3>
    <pre><code>&lt;item id="" chance="10000" maxcount="5"/&gt;&lt;!-- book page --&gt;
&lt;item id="" chance="5000" maxcount="1"/&gt;&lt;!-- glowing rune --&gt;</code></pre>

    <h3>1.4. Formato Lua com Valor</h3>
    <pre><code>[] = {value = 250}, -- Dark Bell
[] = {value = 48}, -- Dark Rosary</code></pre>

    <h3>1.5. Formato Lua com ID Existente</h3>
    <pre><code>[31478] = {value = 280},
[30276] = {value = 8000},</code></pre>

    <h3>1.6. Formato XML com ID Existente</h3>
    <pre><code>&lt;item id="2160" chance="10000" maxcount="5"/&gt;
&lt;item id="2152" chance="8000" maxcount="3"/&gt;</code></pre>

    <h2>2. Formatos de Saída Gerados</h2>
    <p>O sistema sempre retorna no formato padrão:</p>

    <h3>2.1. Para IDs ou Nomes Encontrados</h3>
    <pre><code>2160 -- Crystal Coin
2152 -- Platinum Coin
32979 -- Rainbow Necklace</code></pre>

    <h3>2.2. Para Itens Não Encontrados</h3>
    <pre><code>(ID não encontrado) -- Nome do Item</code></pre>

    <h3>2.3. Para Formato XML</h3>
    <pre><code>&lt;item id="2160" chance="10000" maxcount="5"/&gt;&lt;!-- Crystal Coin --&gt;
&lt;item id="2152" chance="8000" maxcount="3"/&gt;&lt;!-- Platinum Coin --&gt;</code></pre>

    <h3>2.4. Para Formato Lua</h3>
    <pre><code>[2160] = {value = 250}, -- Crystal Coin
[2152] = {value = 48}, -- Platinum Coin</code></pre>

    <h2>3. Tratamento Especial</h2>

    <h3>3.1. Nomes Similares/Erros de Digitação</h3>
    <p>Se você digitar <code>Dark Sbell</code> e o sistema encontrar <code>Dark Bell</code>, ele corrigirá automaticamente no resultado:</p>
    <pre><code>32981 -- Dark Bell  (corrigido automaticamente)</code></pre>

    <h3>3.2. Itens Duplicados</h3>
    <p>Se existirem múltiplos itens com o mesmo nome (ex: 2 itens chamados "Crystal Coin" com IDs diferentes), o sistema mostrará um popup para você escolher qual ID usar.</p>

    <h3>3.3. Capitalização Automática</h3>
    <p>Todos os nomes são padronizados com a primeira letra maiúscula, independente de como foram inseridos:</p>
    <ul>
        <li>Entrada: <code>crystal coin</code></li>
        <li>Saída: <code>2160 -- Crystal Coin</code></li>
    </ul>

    <h2>4. Limitações</h2>
    <ol>
        <li><strong>Limite de Linhas</strong>: O resultado é limitado a 1000 linhas</li>
        <li><strong>Tamanho do Arquivo</strong>: O arquivo XML deve ter no máximo 30MB</li>
        <li><strong>Formato do XML</strong>: Deve ser um items.xml válido do Tibia</li>
    </ol>

    <h2>5. Exemplo Completo</h2>

    <h3>Entrada:</h3>
    <pre><code>[] = {value = 250}, -- Dark Bell
[30276] = {value = 8000},
crystal coin
2160
&lt;item id="" chance="10000" maxcount="5"/&gt;&lt;!-- book page --&gt;</code></pre>

    <h3>Saída:</h3>
    <pre><code>[32981] = {value = 250}, -- Dark Bell
[30276] = {value = 8000}, -- damaged worm head
2160 -- Crystal Coin
2160 -- Crystal Coin
&lt;item id="1955" chance="10000" maxcount="5"/&gt;&lt;!-- Book Page --&gt;</code></pre>

    <div class="note">
        <strong>Nota:</strong> Este documento cobre todos os formatos aceitos e os comportamentos esperados do sistema.
    </div>
</body>
</html>