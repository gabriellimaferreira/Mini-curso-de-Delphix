# Mini-curso-de-Delphix
Reuni o conteudo de alguns videos e a documentção de Delphix, e criei esse mini curso.
Parte 1: O que é o Delphix? (A Analogia da Biblioteca)
Imagine que sua empresa tem uma "Biblioteca Mestra" (os dados de produção). Sempre que um desenvolvedor precisa testar algo, ele pede uma cópia de um livro de 10.000 páginas. Antigamente, você tinha que tirar xerox de cada página, o que levava dias, custava caro e ocupava muito espaço na estante
.
O Delphix funciona como uma tecnologia de "Livro Mágico". Em vez de xerox, ele cria um link instantâneo para o livro original. Se o desenvolvedor quiser escrever notas ou mudar o final da história na sua cópia, ele pode fazer isso sem afetar o livro original. Essas mudanças ocupam apenas o espaço de um post-it. Isso é virtualização de dados
.

--------------------------------------------------------------------------------
Parte 2: Como funciona? (Os 4 Pilares)
Para entender o funcionamento, pense na jornada do dado dentro da plataforma
:
Virtualizar: O Delphix se conecta à sua fonte de produção e faz uma cópia inicial comprimida (geralmente 1/3 do tamanho original)
. Ele mantém um registro contínuo e imutável de todas as mudanças, como uma "máquina do tempo"
.
Identificar e Mascarar: Antes de entregar os dados para os desenvolvedores, o Delphix localiza informações sensíveis (como CPFs ou cartões de crédito) e as substitui por dados fictícios, mas realistas. Isso garante a conformidade com leis como a LGPD e o GDPR
.
Gerenciar: Os administradores têm um ponto central de controle para monitorar quem está usando quais dados e garantir a segurança em nuvem ou on-premises
.
Self-Service: Os usuários finais (devs e testers) ganham controles para manipular seus próprios ambientes de dados: eles podem atualizar, retroceder (rewind) ou compartilhar dados sem abrir chamados para o time de TI
.

--------------------------------------------------------------------------------
Parte 3: Conceitos Chave para o seu "Curso"
Para navegar no Delphix, você precisa dominar estes termos
:
dSource: É a representação virtual e mestre do seu banco de dados de produção. Ele é apenas leitura dentro do Delphix
.
VDB (Virtual Database): É a cópia leve que o desenvolvedor usa. É independente e permite leitura e escrita
.
Timeflow: A linha do tempo cronológica de um conjunto de dados. Você pode navegar nela para encontrar qualquer ponto específico no tempo
.
Snapshot: Uma captura de imagem dos blocos de dados em um momento exato
.
Bookmark: Um marcador que você coloca em um ponto específico do tempo para compartilhar com um colega ou voltar a ele mais tarde
.

--------------------------------------------------------------------------------
Parte 4: Resolução de Caso (Demonstração Assistida)
Cenário: Um desenvolvedor encontrou um erro crítico que só acontece com os dados de ontem às 15h. Antigamente, o DBA levaria 24 horas para restaurar um backup físico
.
Resolução com Delphix:
O desenvolvedor acessa o portal Self-Service
.
Ele seleciona o seu VDB atual.
Na linha do tempo (Timeflow), ele arrasta o cursor até ontem, às 15:00:00 exatos
.
Ele clica em Rewind (Retroceder)
.
Resultado: Em poucos minutos, o banco de dados é resetado para aquele estado exato, permitindo que ele identifique o erro imediatamente
.

--------------------------------------------------------------------------------
Parte 5: Exercício para o Aluno
Agora é sua vez de aplicar o que aprendeu! Imagine que você é o Administrador de Dados de uma grande empresa.
Tarefa: Sua equipe de QA (testes) vai começar a testar uma nova funcionalidade de pagamento. Eles precisam de uma cópia dos dados de produção, mas, por segurança, os números de cartões de crédito reais não podem sair do ambiente de produção.
Pergunta: Descreva, utilizando os pilares do Delphix, quais etapas você seguiria para entregar esses dados de forma rápida e segura para a equipe de QA.
(Dica: Lembre-se de mencionar a ingestão do dado, o processo de proteção e a entrega final via VDB).

