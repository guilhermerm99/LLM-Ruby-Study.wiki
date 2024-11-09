### **Parte 4: Programação Orientada a Objetos**

```markdown
# Parte 4: Programação Orientada a Objetos

Implementação das classes `Dessert` e `JellyBean` com métodos específicos.

```ruby
class Dessert
    attr_accessor :name, :calories

    def initialize(name, calories)
        @name = name
        @calories = calories
    end

    def healthy?
        calories < 200
    end

    def delicious?
        true
    end
end

class JellyBean < Dessert
    attr_accessor :flavor

    def initialize(name, calories, flavor)
        super(name, calories)
        @flavor = flavor
    end

    def delicious?
        flavor != "black licorice"
    end
end
```

**Contribuição do LLM**: Ajuda para entender herança em Ruby e distinguir métodos de instância e de classe.
