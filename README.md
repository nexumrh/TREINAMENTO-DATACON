# TREINAMENTO DATACON

Site do treinamento do DATACON: https://nexumrh.github.io/TREINAMENTO-DATACON/

- **Página inicial:** entrada com código e senha para os cursos do SOLUTION, da equipe técnica e do Admin Master. O Admin Master gera o código e a senha em Treinamentos.
- **player.js:** o player do treinamento (tela do sistema, moldura e seta, voz e prova), usado pelo DATACON CAIXA.
- **vitrine/:** o próprio DATACON com dados de exemplo, uma cópia por portal, mostrada dentro do treinamento. Não chama o servidor e não grava nada no aparelho.

O site é montado pelo GitHub Actions a partir do repositório `nexumrh/datacon` (pasta `web/vitrine`) e do `nexumrh/datacon-caixa`, a cada hora e a cada envio.
