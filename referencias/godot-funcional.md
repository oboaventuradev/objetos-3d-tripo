# Deixando o objeto funcional na Godot 4

Modelos de código em GDScript. Se o projeto for em C#, traduza mantendo a mesma estrutura. Adapte as teclas e os nomes ao jogo
da pessoa; não substitua sistemas que ela já tem (inventário, interação) sem perguntar.

## Estrutura da cena

```
Ferramenta (RigidBody3D)          ← física; pode ser pego e solto
├── Colisao (CollisionShape3D)     ← caixa ou cápsula simples, nunca a malha da Tripo
├── Modelo (Node3D)                ← o .glb instanciado, com escala e rotação medidas
│   └── PivoBraco (Node3D)         ← só se houver peça móvel: o eixo da articulação
│       └── <peças do segmento>
├── Area (Area3D + CollisionShape3D) ← alcance para "apertar E"
└── Som (AudioStreamPlayer3D)
```

## Escala e orientação

```gdscript
# tamanho_real em metros do maior eixo (ex.: 0.42 para uma chave de roda)
func ajustar_modelo(modelo: Node3D, tamanho_real: float) -> void:
	var caixa := AABB()
	var primeira := true
	for m in modelo.find_children("*", "MeshInstance3D", true, false):
		var a: AABB = m.global_transform * m.get_aabb()
		caixa = a if primeira else caixa.merge(a)
		primeira = false
	var maior := maxf(caixa.size.x, maxf(caixa.size.y, caixa.size.z))
	modelo.scale *= tamanho_real / maior
```

## Interagir com uma tecla

```gdscript
extends RigidBody3D

@export var nome_acao := "usar"
var jogador_perto := false

func _ready() -> void:
	$Area.body_entered.connect(func(c): if c.is_in_group("jogador"): jogador_perto = true)
	$Area.body_exited.connect(func(c): if c.is_in_group("jogador"): jogador_perto = false)

func _unhandled_input(evento: InputEvent) -> void:
	if jogador_perto and evento.is_action_pressed(nome_acao):
		usar()

func usar() -> void:
	$Som.play()          # som no mesmo instante da ação
	# a função do objeto: girar a peça, encher, apertar, ligar…
```

## Peça que gira num pivô (alavanca, braço de macaco)

```gdscript
@export var angulo_min := -10.0
@export var angulo_max := 35.0
var abertura := 0.0   # 0..1

func _process(delta: float) -> void:
	$Modelo/PivoBraco.rotation_degrees.x = lerpf(angulo_min, angulo_max, abertura)
```

Para colocar o pivô no lugar certo: crie o `Node3D` na posição da articulação, mova as peças do segmento para dentro dele
**preservando a posição no mundo** e só então gire o pivô.

## Pegar e carregar

O jeito mais simples: ao pegar, desligue a física (`freeze = true`), prenda o objeto a um ponto na mão/câmera do jogador; ao soltar,
volte `freeze = false`. Se o jogo já tem um sistema de pegar objetos, use o dele.

## Conferência antes de entregar

- O objeto parado não afunda nem flutua.
- Pegar, usar e soltar funcionam várias vezes seguidas.
- O som toca junto com a ação, não antes.
- O jogo não quebra se o `.glb` for apagado (substituto aparece).
