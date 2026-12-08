index.html
<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Boas-vindas</title>

    <style>
        body {
            font-family: Arial, sans-serif;
            background: #101827;
            color: white;
            text-align: center;
            padding: 80px 20px;
        }

        input, button {
            padding: 12px;
            margin: 8px;
            border-radius: 8px;
            border: none;
        }

        button {
            background: #2563eb;
            color: white;
            cursor: pointer;
        }

        #mensagem {
            margin-top: 25px;
            font-size: 24px;
        }
    </style>
</head>

<body>

    <h1>Seja bem-vindo!</h1>

    <p>Digite seu nome abaixo:</p>

    <input
        type="text"
        id="nome"
        placeholder="Seu nome"
    >

    <button onclick="saudar()">Entrar</button>

    <h2 id="mensagem"></h2>

    <script>
        function saudar() {
            let nome = document.getElementById("nome").value.trim();

            if (nome === "") {
                alert("Digite seu nome!");
                return;
            }

            document.getElementById("mensagem").textContent =
                "Bem-vindo, " + nome + "!";
        }
    </script>

</body>
</html>
