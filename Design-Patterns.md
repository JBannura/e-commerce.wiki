Strategy:
	É muito necessário e utilizado no projeto. Principalmente para 2 coisas: ele sempre é acionado quando o estado de qualquer produto é atualizado, ele direciona para o método certo que vai par ao banco trocar a informação e estado do pedido e criar o corpo do email utilizado para enviar ao usuário depois.

Observer:
	extensão do strategy, ta constantement olhando para ver se o estado dos pedidos é alterado, quando é, ele pega o corpo do email cirado e o usuario cadstrado no ecommerce e envia o email com status atual do pedido.


