### **Parte 1: Funções com Strings**

```markdown
# Parte 1: Funções com Strings

## (a) Verificar Palíndromo
Este exercício envolve a criação de uma função que identifica palíndromos ignorando caracteres não alfabéticos.

```ruby
def palindrome?(string)
    normalized_str = string.downcase.gsub(/\W/, '')
    normalized_str == normalized_str.reverse
end
```

**Contribuição do LLM**: O LLM ajudou a refinar a expressão regular e sugeriu métodos encadeados, tornando a função mais concisa e eficiente.

## (b) Contagem de Palavras
A função conta palavras em uma string e retorna um hash com as frequências.

```ruby
def count_words(string)
    words = string.downcase.scan(/\b\w+\b/)
    words.each_with_object(Hash.new(0)) { |word, hash| hash[word] += 1 }
end
```

**Contribuição do LLM**: Auxiliou na construção e otimização do hash usando iteradores.