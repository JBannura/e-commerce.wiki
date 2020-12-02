### # Strategy:
	É muito necessário e utilizado no projeto. Principalmente para 2 coisas: ele sempre é acionado quando o estado de qualquer produto é atualizado, normalmente à partir da tela de Status, como também é apresentado em nosso diagrama de sequência; Ele direciona o programa ao método correto que vai acessar o banco, trocar a informação e estado do pedido e criar o corpo do e-mail utilizado para enviar ao usuário posteriormente. Os métodos envolvidos nesta troca são: pagamento_confirmado, pedido_enviado, sendo_entregue e entrega_confirmado. Note que o nome do método é idêntico à sua funcionalidade sendo assim autoexplicativo.

Observer:
	extensão do strategy, ta constantement olhando para ver se o estado dos pedidos é alterado, quando é, ele pega o corpo do email cirado e o usuario cadstrado no ecommerce e envia o email com status atual do pedido.


