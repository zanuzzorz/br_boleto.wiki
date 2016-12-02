## Como usar
Gerando boletos bancários com a gem

**Vejamos um exemplo com o banco Unicred**

```ruby
boleto_unicred = BrBoleto::Boleto::Unicred.new do |boleto|
  boleto.conta = {
    razao_social:   'EMPRESA EMITENTE',
    cpf_cnpj:       '77.777.777/7777-77',
    carteira:       '09',
    agencia:        '2121',
    codigo_cedente: '123456',
    conta_corrente: '1111111',
  }
  boleto.pagador do |pag|
    pag.nome     = 'Benjamin Francisco Marcos Vinicius Fernandes'
    pag.cpf_cnpj = '999.999.999-99'
    pag.endereco = 'Rua Principal s/n 881'
    pag.bairro   = 'Centro'
    pag.cep      = '79210-972'
    pag.cidade   = 'Anastácio'
    pag.uf       = 'MS'
  end
  boleto.numero_documento      = '157804'
  boleto.data_vencimento       = Date.parse('06/09/2016')
  boleto.valor_documento       = 147.899
end
```
**Campos do Boleto**

Segue abaixo os métodos para serem chamados, no momento de renderizar os boletos, com isso, é possível utilizar as informações que compõem o boleto. 

```ruby
boleto_unicred.codigo_de_barras

boleto_unicred.conta.codigo_banco_formatado  # Retorna o código do banco, junto com seu dígito.

boleto_unicred.linha_digitavel

boleto_unicred.nosso_numero

boleto_unicred.numero_documento

boleto_unicred.conta.agencia_codigo_cedente  # Retorna os dados formatadados conforme o banco.

boleto_unicred.valor_documento

boleto_unicred.especie

boleto_unicred.especie_documento

boleto_unicred.data_vencimento

boleto_unicred.aceite

boleto_unicred.conta.carteira_formatada      # Formata a carteira, para mostrar no boleto.
```