## Como usar
Gerando arquivos de remessa com a gem

### CNAB 240
Um arquivo de remessa é composto de UM ou VÁRIOS lotes (class BrBoleto::Remessa::Lote). Estes lotes são compostos de UM ou VÁRIOS pagamentos (class BrBoleto::Remessa::Pagamento).

Por exemplo, você gerou 2 boletos, e precisa criar um arquivo de remessa para os mesmos. Deve ser criado(instanciado) 2 pagamentos(BrBoleto::Remessa::Pagamento) onde deverão ter os dados requeridos do pagamento de cada boleto. (pagamento 1 com dados do boleto 1 e pagamento 2 com os dados do boleto 2). Com isso, deve-se instanciar um lote passando os dois pagamentos instanciados. Esse lote você adiciona aos lotes da remessa e chama o método dados_do_arquivo do objeto de Remessa do banco referente.

**Vejamos um exemplo com o banco Unicred**
```ruby
boleto = BrBoleto::Boleto::Unicred.new({
  conta: {
    razao_social:   'EMPRESA EMITENTE',
    cpf_cnpj:       '33.486.451/0001-30',
    carteira:       '09',
    agencia:        '7502',
    codigo_cedente: '433919',
    conta_corrente: '1549049',
  },
  pagador: {
    nome:     'Benjamin Francisco Marcos Vinicius Fernandes',
    cpf_cnpj: '787.933.211-12',
    endereco: 'Rua Principal s/n 881',
    bairro:   'Centro',
    cep:      '79210-972',
    cidade:   'Anastácio',
    uf:       'MS',
    nome_avalista:      'Avalista',
    documento_avalista: '840.106.990-43'
  },
  numero_documento: 157804,
  valor_documento:  147.899,
  data_vencimento:  Date.parse('06/09/2016'),  
})

pagamento = BrBoleto::Remessa::Pagamento.new({
  nosso_numero:     boleto.nosso_numero,
  numero_documento: boleto.numero_documento,
  data_vencimento:  boleto.data_vencimento,
  valor_documento:  boleto.valor_documento,
  pagador:          boleto.pagador
})

lote = BrBoleto::Remessa::Lote.new(pagamentos: [pagamento])

remessa = BrBoleto::Remessa::Cnab240::Unicred.new({
  conta: {
    razao_social:   'EMPRESA EMITENTE',
    cpf_cnpj:       '33.486.451/0001-30',
    carteira:       '09',
    agencia:        '7502',
    codigo_cedente: '433919',
    conta_corrente: '1549049',
  },
  lotes: lote,
  sequencial_remessa:  1
})

remessa.dados_do_arquivo
```
Com isso irá gerar uma string com os dados para o arquivo de remessa.

### CNAB 400
O CNAB400 é composto por 1 ou vários pagamentos. A diferença de utilização entre o CNAB 240 e o 400 é que no 400 não existe lotes, apenas pagamentos. 

**Exemplo com o banco Unicred**
```ruby
boleto = BrBoleto::Boleto::Unicred.new({
  conta: {
    razao_social:   'EMPRESA EMITENTE',
    cpf_cnpj:       '33.486.451/0001-30',
    carteira:       '14',
    agencia:        '3040',
    codigo_cedente: '82819',
    conta_corrente: '54843',
  },
  pagador: {
    nome:               'Benjamin Francisco Marcos',
    cpf_cnpj:           '787.933.211-12',
    endereco:           'Rua Principal s/n 881',
    bairro:             'Centro',
    cep:                '79210-972',
    cidade:             'Anastácio',
    uf:                 'MS',
    nome_avalista:      'Avalista',
    documento_avalista: '840.106.990-43'
  },
  numero_documento: 157804,
  valor_documento:  147.899,
  data_vencimento:  Date.parse('06/09/2016'),  
})

pagamento = BrBoleto::Remessa::Pagamento.new({
  nosso_numero:     boleto.nosso_numero,
  data_vencimento:  boleto.data_vencimento,
  valor_documento:  boleto.valor_documento,
  pagador:          boleto.pagador
})

lote = BrBoleto::Remessa::Lote.new(pagamentos: [pagamento])

remessa = BrBoleto::Remessa::Cnab400::Unicred.new({
  conta: {
    razao_social:   'EMPRESA EMITENTE',
    cpf_cnpj:       '33.486.451/0001-30',
    carteira:       '21',
    agencia:        '3040',
    codigo_cedente: '82819',
    conta_corrente: '54843',
    codigo_empresa: '433919',
  },
  pagamentos: [pagamento],
  sequencial_remessa:  1
})


remessa.dados_do_arquivo
```