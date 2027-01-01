# lista-mercado

App de lista de mercado compartilhada.

## Desenvolvimento e containers

Este checkout de código não define um Compose de desenvolvimento. Use as ferramentas locais documentadas para backend (Composer/PHP/Laravel) e frontend (Flutter), além dos testes/CI do projeto; não crie containers ou stacks temporárias por tarefa/branch. O Compose em `/srv/apps/lista-mercado` é runtime/homologação e não deve ser usado como ambiente de teste de feature. Deploy é separado do desenvolvimento e deve ocorrer apenas pelo fluxo aprovado no diretório canônico do servidor. Se um ambiente Docker de desenvolvimento vier a ser necessário, estabeleça uma única stack persistente após autorização explícita — nunca uma stack por ajuste.
