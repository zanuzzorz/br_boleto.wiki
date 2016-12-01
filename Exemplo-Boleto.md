## Como usar
Gerando boletos bancários com a gem

**Vejamos um exemplo com o banco Unicred**

```ruby
boleto_unicred = BrBoleto::Boleto::Unicred.new do |boleto|
  boleto.conta = {
    razao_social:   'EMPRESA EMITENTE',
    cpf_cnpj:       '33.486.451/0001-30',
    carteira:       '09',
    agencia:        '7502',
    codigo_cedente: '433919',
    conta_corrente: '1549049',
  }
  boleto.pagador do |pag|
    pag.nome     = 'Benjamin Francisco Marcos Vinicius Fernandes'
    pag.cpf_cnpj = '787.933.211-12'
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