# Baia-de-Mat-ria-prima<!DOCTYPE html>
<script>
const BAIS = [
{ id: 1, nome: 'Chumb', valor: 0 },
{ id: 2, nome: 'Chumb', valor: 0 },
{ id: 3, nome: 'RCRF', valor: 0 },
{ id: 4, nome: 'Quartzo', valor: 0 },
{ id: 5, nome: 'F.MIN', valor: 0 },
{ id: 6, nome: 'RDEG', valor: 0 },
{ id: 7, nome: 'RLAP', valor: 0 },
{ id: 8, nome: 'Silicio', valor: 0 },
{ id: 9, nome: 'Mix', valor: 0 },
{ id: 10, nome: 'RLap', valor: 0 }
];


const grid = document.getElementById('grid');
const total = document.getElementById('total');
const status = document.getElementById('status');


BAIS.forEach((b) => {
const box = document.createElement('div');
box.className = 'bay';
const h3 = document.createElement('h3');
h3.textContent = `Baia ${b.id}`;
const nameField = document.createElement('div');
nameField.className = 'field';
const nameInput = document.createElement('input');
nameInput.type = 'text';
nameInput.value = b.nome;
nameInput.name = `nome_${b.id}`;
nameField.append(nameInput);


const percField = document.createElement('div');
percField.className = 'field';
const input = document.createElement('input');
input.type = 'number'; input.min = '0'; input.max = '100'; input.step = '0.1';
input.inputMode = 'decimal'; input.placeholder = '0'; input.value = b.valor;
input.name = `baia_${b.id}`;
const suf = document.createElement('span');
suf.className = 'suffix'; suf.textContent = '%';
percField.append(input, suf);


box.append(h3, nameField, percField);
grid.append(box);
});


function calc(){
const inputs = grid.querySelectorAll('input[type=number]');
let sum = 0; let invalid = false;
inputs.forEach(i=>{
const v = parseFloat(i.value.replace(',', '.'));
if(!isNaN(v)){
if(v < 0 || v > 100) invalid = true;
sum += v;
}
});
total.textContent = `Total: ${sum.toFixed(1)}%`;
if(invalid){
status.className = 'status error';
status.textContent = 'Há valores fora do intervalo 0–100%.';
} else if(Math.abs(sum - 100) < 0.001){
status.className = 'status ok';
status.textContent = 'Perfeito! A soma fecha 100%.';
} else if(sum > 100){
status.className = 'status error';
status.textContent = 'A soma ultrapassa 100%.';
} else {
status.className = 'status warn';
status.textContent = 'A soma ainda não fecha 100%.';
}
}


grid.addEventListener('input', calc);
calc();


document.getElementById('btn-export').addEventListener('click', () => {
const data = BAIS.map(b => {
const nomeInput = document.querySelector(`[name=nome_${b.id}]`);
const input = document.querySelector(`[name=baia_${b.id}]`);
const v = parseFloat((input.value||'0').replace(',', '.')) || 0;
return { id: b.id, nome: nomeInput.value, percentual: +v.toFixed(2) };
});
const blob = new Blob([JSON.stringify({ atualizadoEm: new Date().toISOString(), baias: data }, null, 2)], {type:'application/json'});
const url = URL.createObjectURL(blob);
const a = document.createElement('a');
a.href = url; a.download = 'baias_percentuais.json'; a.click();
URL.revokeObjectURL(url);
});


document.getElementById('btn-reset').addEventListener('click', () => {
setTimeout(calc, 0);
});
</script>
</body>
</html>
