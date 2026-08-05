# Projeto: Mistura de Cores com Distribuição Normal 🎨

## Introdução
Este projeto foi desenvolvido como parte das atividades do Khan Academy.  
O objetivo é simular uma mistura de cores usando pontos desenhados em posições aleatórias, mas seguindo uma **distribuição normal**.  
Assim, a maioria dos pontos se concentra em torno do centro da tela, enquanto alguns se espalham para as bordas.  

Além disso, também aplicamos a distribuição normal para gerar uma paleta de cores, criando uma mistura orgânica e natural.

---

## Código completo

```javascript
// Função para gerar números com distribuição normal (Box-Muller)
var randomGaussian = function(mean, sd) {
    var u = random(1);
    var v = random(1);
    var z = Math.sqrt(-2 * Math.log(u)) * Math.cos(2 * Math.PI * v);
    return mean + z * sd;
};

// Tela padrão do Khan Academy (400x400)
background(255);
noStroke();

for (var i = 0; i < 1000; i++) {
    // posição central com variação
    var x = randomGaussian(width/2, 60);
    var y = randomGaussian(height/2, 60);
    
    // cores também com distribuição normal
    var r = randomGaussian(150, 40);
    var g = randomGaussian(100, 40);
    var b = randomGaussian(200, 40);
    
    fill(r, g, b, 100);
    ellipse(x, y, 8, 8);
}
