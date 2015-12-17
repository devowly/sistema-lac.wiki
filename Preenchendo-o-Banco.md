# Como preencher o banco com dados.
É necessário a adição de um arquivo com a extensão .json. Neste arquivo nós informamos o modelo e seus dados. Ele será automaticamente carregado e seus dados irão para o banco.

Exemplo:

    [
      {
        "model": "CarrosselSlide",
        "data": {
          "id": 1,
          "titulo": "Vários exames laboratoriais",
          "texto": "Mais de 50 tipos de exames laboratoriais.",
          "texto_botao": "Ver lista de exames",
          "imagem_dir": "./imagems/carrosselSlides/",
          "imagem_arquivo": "slide01.jpg",
          "endereco_botao": "#examesOrientacoes"
        }
      }
    ];