### **Parte 5: Acesso com Histórico (Metaprogramação)**

```markdown
# Parte 5: Acesso com Histórico (Metaprogramação)

Implementação de `attr_accessor_with_history` para rastrear valores de atributos.

```ruby
class Class
    def attr_accessor_with_history(attr_name)
        attr_name = attr_name.to_s
        attr_reader attr_name
        attr_reader attr_name + "_history"
        class_eval %Q{
            def #{attr_name}=(value)
                @#{attr_name}_history ||= [nil]
                @#{attr_name}_history << value
                @#{attr_name} = value
            end
        }
    end
end
```

**Contribuição do LLM**: Ofereceu dicas para criar `class_eval` dinâmico para métodos de acesso com histórico.
