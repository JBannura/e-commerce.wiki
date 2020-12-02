### Strategy:
	
É muito necessário e utilizado no projeto. Principalmente para 2 coisas: ele sempre é acionado quando o estado de qualquer produto é atualizado, 
normalmente à partir da tela de Status, como também é apresentado em nosso diagrama de sequência; Ele direciona o programa ao método correto que vai 
acessar o banco, trocar a informação e estado do pedido e criar o corpo do e-mail utilizado para enviar ao usuário posteriormente. Os métodos envolvidos 
nesta troca são: 'pagamento_confirmado', 'pedido_enviado', 'sendo_entregue' e 'entrega_confirmado'. Note que o nome do método é idêntico à sua funcionalidade sendo assim autoexplicativo.

### Observer:

Considerado em nossa arquitetura uma extensão do Strategy apresentado anteriormente, ele esta constantemente monitorando o estado dos pedidos para 
verificar se os mesmos são alterados. Quando ele verifica que o status de um pedido foi atualizado, ele pega o corpo do e-mail já criado junto ao usuário 
cadastrado no e-commerce vinculado e envia o status atual do pedido pelo e-mail. Os métodos e classes envolvidos neste padrão são: a classe 'Notifica.py' e
 o método 'sendEmail'. Ambos fazem parte do conteúdo que monitora e envia o e-mail.


