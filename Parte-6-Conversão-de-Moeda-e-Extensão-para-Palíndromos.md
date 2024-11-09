### **Parte 6: Conversão de Moeda e Extensão para Palíndromos**

```markdown
# Parte 6: Conversão de Moeda e Extensão para Palíndromos

## Conversão de Moedas
Extensão da classe `Numeric` para suporte a conversão de moedas.

```ruby
class Numeric
    @@currencies = {'dollar' => 1, 'yen' => 0.013, 'euro' => 1.292, 'rupee' => 0.019}

    def method_missing(method_id)
        singular_currency = method_id.to_s.gsub(/s$/, '')
        if @@currencies.has_key?(singular_currency)
            self * @@currencies[singular_currency]
        else
            super
        end
    end

    def in(currency)
        singular_currency = currency.to_s.gsub(/s$/, '')
        self / @@currencies[singular_currency]
    end
end
```

## Extensão de String para Palíndromo

```ruby
class String
    def palindrome?
        normalized_str = self.downcase.gsub(/\W/, '')
        normalized_str == normalized_str.reverse
    end
end
```

**Contribuição do LLM**: Auxílio na extensão de classes básicas no Ruby para atender requisitos de forma eficaz.
