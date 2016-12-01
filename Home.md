# Bem vindo a Wiki do br_boleto!

Emissão de Boletos Bancários em Ruby.

## Instalação

**Manualmente**
```ruby
gem install br_boleto
```
**Gemfile**
```ruby
gem 'br_boleto'
```
## Como usar

### Começando
Em todas as classes desenvolvidas é possível instanciar objetos em forma de `Hash` ou `Block`. Exemplo:
```ruby
obj1 = BrBoleto::Pagador.new(nome: 'João')
obj2 = BrBoleto::Pagador.new do |pagador|
  pagador.nome = 'João'
end
```

As associações também podem ser instanciadas em forma de `Hash`ou `Block`. Exemplo:
```ruby
boleto1 = BrBoleto::Boleto::Sicoob.new do |boleto|
   boleto.conta do |ct|
      ct.agencia  = 1234
      ct.carteira  = 1
   end
end

 boleto1.conta.agencia
 # => "1234"

# OU

boleto2 = BrBoleto::Boleto::Sicoob.new({
   conta: {
      agencia:  7465,
      carteira: 2
   }
}

 boleto2.conta.agencia
 # => "7465"

# OU

conta = BrBoleto::Conta::Sicoob.new(agencia:  4522)
boleto2 = BrBoleto::Boleto::Sicoob.new(conta: conta)
boleto2.conta.agencia
 # => "4522"
```


### Classes auxiliares
Devido a falta de padronização de regras e nomenclaturas entre os banco, essa gem é composta por classes auxiliares para conseguir manter o minimo de padronização com sua utilização e nomenclaturas.

#### Conta
Para gerar **boletos** e **remessas**  é necessário de uma conta bancária, certo? Pensando nisso foi criado uma classe onde contém todas as regras e informações referente a conta bancária. Existe uma classe para cada banco desenvolvido.  **Vejamos um exemplo com o banco Sicoob:**
```ruby
conta = BrBoleto::Conta::Sicoob.new({
  codigo_beneficiario:     '253167',
  codigo_beneficiario_dv:  '4', # Se não passar o dv irá gerar automaticamente
  conta_corrente:    '887469',
  conta_corrente_dv: '7', # Se não passar o dv irá gerar automaticamente
  agencia:           '3069',
  carteira:          '1',
  modalidade:        '02'  ,
  razao_social:      'Razao Social emitente',
  cpf_cnpj:          '98137264000196',
  endereco:          'Rua nome da rua, 9999',
})
  
```

#### Pagador
O pagador é o "cliente" que vai pagar o boleto/cobrança. É utilizado no boleto e no Pagamento da remessa.
```ruby
pagador = BrBoleto::Pagador.new do
  nome =      'João da Silva'
  cpf_cnpj =  '33.669.170/0001-12' # Gerado pelo gerador de cnpj
  endereco =  'RUA DO PAGADOR'
  bairro =    'Bairro do pagador'
  cep =       '89885-000'
  cidade =    'Chapecó'
  uf =        'SC'
  nome_avalista =      'Maria avalista'
  documento_avalista = '840.106.990-43' # Gerado pelo gerador de CPF
end
```

#### Pagamento
É utilizado apenas para gerar remessas. Cada pagamento representa 1 boleto (por exemplo). Exemplo:

```ruby
pagamento = BrBoleto::Remessa::Pagamento.new({
  nosso_numero:     "123456",
  numero_documento: "977897",
  data_vencimento:  Date.tomorrow,
  valor_documento:  100.12,
  pagador:          { 
    nome:     'João da Silva',
    cpf_cnpj: '33.669.170/0001-12', # Gerado pelo gerador de pdf online
    # ....
  },
  data_emissao:      Date.today, # Valor default
  valor_mora:        0.0, # Valor default
  valor_desconto:    0.0, # Valor default
  valor_iof:         0.0, # Valor default
  valor_abatimento:  0.0, # Valor default
  cod_desconto:      '0', # Valor default
  desconto_2_codigo: '0', # Valor default
  desconto_2_valor:  0.0, # Valor default
  desconto_3_codigo: '0', # Valor default
  desconto_3_valor:  0.0, # Valor default
  codigo_multa:      '3', # Valor default
  codigo_juros:      '3', # Valor default
  valor_multa:       0.0, # Valor default
  valor_juros:       0.0, # Valor default
  parcela:           '1', # Valor default
  tipo_impressao:    '1', # Valor default
  tipo_emissao:      '2', # Valor default
  identificacao_ocorrencia: '01', # Valor default
  especie_titulo:           '01', # Valor default
  codigo_moeda:             '9', # Valor default
  forma_cadastramento:      '0', # Valor default
  emissao_boleto:           '2', # Valor default
  distribuicao_boleto:      '2', # Valor default
})
```

### Sobrescrevendo classes e validações

Você pode usar as próprias classes da gem, porém, **recomendo criar uma subclasse** para os bancos que você gostaria de desenvolver. Com isso também é possível sobrescrever validações e métodos da gem. (*Isso pode ser útil caso precise tratar alguma particularidade*)

## Exemplos de uso

* [Boleto](https://github.com/zanuzzorz/br_boleto/wiki/Exemplo-Boleto)

* [Arquivo de Remessa](https://github.com/zanuzzorz/br_boleto/wiki/Exemplo-Remessa)

## Documentação

* [Bancos](https://github.com/Brunomm/br_boleto/tree/master/documentacoes_boletos)

## Bugs
* <http://github.com/Brunomm/br_boleto/issues>