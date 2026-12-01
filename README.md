# mythical-craft-loja
Loja do servidor MYTHICAL CRAFT 

<!DOCTYPE html>
<html lang="pt-BR">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>MYTHICAL CRAFT | Loja</title>
<style>
*{box-sizing:border-box;margin:0;padding:0}
body{
  background:#080808;
  color:#fff;
  font-family:Arial,sans-serif;
}
header{
  padding:30px 15px;
  text-align:center;
  background:#101010;
  border-bottom:2px solid #b00000;
}
header h1{
  font-size:30px;
  letter-spacing:3px;
}
header p{color:#aaa;margin-top:8px}
.hero{
  text-align:center;
  padding:45px 15px 30px;
}
.hero h2{font-size:27px;margin-bottom:10px}
.hero p{color:#aaa}
main{
  max-width:900px;
  margin:auto;
  padding:20px;
}
.kits{
  display:grid;
  grid-template-columns:repeat(auto-fit,minmax(260px,1fr));
  gap:22px;
}
.kit{
  background:#141414;
  border:1px solid #292929;
  border-radius:14px;
  padding:22px;
  text-align:center;
  transition:.2s;
}
.kit:hover{
  border-color:#b00000;
  transform:translateY(-4px);
}
.kit h3{font-size:23px;margin:12px 0}
.preco{
  color:#ff3333;
  font-size:27px;
  font-weight:bold;
  margin:15px 0;
}
.itens{
  display:grid;
  grid-template-columns:repeat(3,1fr);
  gap:12px;
  margin:20px 0;
}
.item{
  background:#202020;
  border-radius:9px;
  padding:10px 4px;
  font-size:11px;
  color:#ddd;
}
.item img{
  width:38px;
  height:38px;
  object-fit:contain;
  image-rendering:pixelated;
  display:block;
  margin:0 auto 7px;
}
button{
  width:100%;
  padding:13px;
  background:#b00000;
  color:white;
  border:0;
  border-radius:8px;
  font-size:16px;
  font-weight:bold;
  cursor:pointer;
}
button:hover{background:#e00000}
.aviso{
  color:#888;
  text-align:center;
  font-size:12px;
  margin-top:12px;
}
footer{
  text-align:center;
  padding:25px;
  margin-top:35px;
  color:#777;
  border-top:1px solid #222;
}
</style>
</head>
<body>

<header>
  <h1>MYTHICAL CRAFT</h1>
  <p>LOJA OFICIAL</p>
</header>

<section class="hero">
  <h2>ESCOLHA SEU KIT</h2>
  <p>Prepare-se para dominar a anarquia!</p>
</section>

<main>
<div class="kits">

<section class="kit">
  <h3>💎 KIT DIAMANTE</h3>
  <p>Equipamentos completos de diamante</p>
  <div class="preco">R$ 2,00</div>

  <div class="itens">
    <div class="item"><img src="https://mcasset.cloud/1.21.4/assets/minecraft/textures/item/diamond_helmet.png">Capacete</div>
    <div class="item"><img src="https://mcasset.cloud/1.21.4/assets/minecraft/textures/item/diamond_chestplate.png">Peitoral</div>
    <div class="item"><img src="https://mcasset.cloud/1.21.4/assets/minecraft/textures/item/diamond_leggings.png">Calça</div>
    <div class="item"><img src="https://mcasset.cloud/1.21.4/assets/minecraft/textures/item/diamond_boots.png">Botas</div>
    <div class="item"><img src="https://mcasset.cloud/1.21.4/assets/minecraft/textures/item/diamond_sword.png">Espada</div>
    <div class="item"><img src="https://mcasset.cloud/1.21.4/assets/minecraft/textures/item/diamond_pickaxe.png">Picareta</div>
    <div class="item"><img src="https://mcasset.cloud/1.21.4/assets/minecraft/textures/item/diamond_axe.png">Machado</div>
    <div class="item"><img src="https://mcasset.cloud/1.21.4/assets/minecraft/textures/item/diamond_shovel.png">Pá</div>
    <div class="item"><img src="https://mcasset.cloud/1.21.4/assets/minecraft/textures/item/diamond_hoe.png">Enxada</div>
  </div>

  <p>+ 2 packs de maçãs douradas (128 unidades)</p>
  <br>
  <button onclick="alert('Entre em contato com a administração para comprar o Kit Diamante!')">COMPRAR KIT</button>
</section>

<section class="kit">
  <h3>🔥 KIT NETHERITE</h3>
  <p>Equipamentos completos de netherite</p>
  <div class="preco">R$ 5,00</div>

  <div class="itens">
    <div class="item"><img src="https://mcasset.cloud/1.21.4/assets/minecraft/textures/item/netherite_helmet.png">Capacete</div>
    <div class="item"><img src="https://mcasset.cloud/1.21.4/assets/minecraft/textures/item/netherite_chestplate.png">Peitoral</div>
    <div class="item"><img src="https://mcasset.cloud/1.21.4/assets/minecraft/textures/item/netherite_leggings.png">Calça</div>
    <div class="item"><img src="https://mcasset.cloud/1.21.4/assets/minecraft/textures/item/netherite_boots.png">Botas</div>
    <div class="item"><img src="https://mcasset.cloud/1.21.4/assets/minecraft/textures/item/netherite_sword.png">Espada</div>
    <div class="item"><img src="https://mcasset.cloud/1.21.4/assets/minecraft/textures/item/netherite_pickaxe.png">Picareta</div>
    <div class="item"><img src="https://mcasset.cloud/1.21.4/assets/minecraft/textures/item/netherite_axe.png">Machado</div>
    <div class="item"><img src="https://mcasset.cloud/1.21.4/assets/minecraft/textures/item/netherite_shovel.png">Pá</div>
    <div class="item"><img src="https://mcasset.cloud/1.21.4/assets/minecraft/textures/item/netherite_hoe.png">Enxada</div>
  </div>

  <p>+ 2 packs de maçãs douradas (128 unidades)</p>
  <br>
  <button onclick="alert('Entre em contato com a administração para comprar o Kit Netherite!')">COMPRAR KIT</button>
</section>

</div>
<p class="aviso">Os encantamentos não estão incluídos.</p>
</main>

<footer>
  MYTHICAL CRAFT © 2026<br>
  Todos os direitos reservados.
</footer>

</body>
</html>
