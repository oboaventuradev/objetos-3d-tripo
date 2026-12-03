# Unity, Unreal, Three.js e Roblox

Mesmos princípios da Godot ([godot-funcional.md](godot-funcional.md)): escala medida, colisão simples, peças em pivôs, som no
instante da ação e um substituto se o arquivo faltar. Use os sistemas que o projeto da pessoa já tem.

## Formato do arquivo

| Engine | Formato | Como pedir à Tripo |
|---|---|---|
| Godot | GLB | o padrão da CLI |
| Unity | FBX (ou GLB com o pacote glTFast) | `tripo make <task_id> --then convert:fbx` |
| Unreal | FBX | `tripo make <task_id> --then convert:fbx` |
| Three.js / web | GLB | o padrão; se ficar pesado, `--then decimate:20000` |
| Roblox | FBX (até 20 mil triângulos por malha) | `tripo make <task_id> --then decimate:20000,convert:fbx` |

Conversões e reduções são cobradas: confirme antes.

## Unity (C#)

- Importe o FBX em `Assets/Objetos/<nome>/`; no importador, confira **Scale Factor** e a orientação (eixo Z para frente).
- `Rigidbody` + `BoxCollider`/`CapsuleCollider` (não `MeshCollider` com a malha da Tripo).
- Peça móvel: um `GameObject` vazio na articulação como pai das peças; gire com `transform.localRotation`.
- Interação: `OnTriggerEnter`/`OnTriggerExit` num collider com **Is Trigger** e a tecla pelo Input System do projeto.
- Som: `AudioSource` com `PlayOneShot` no mesmo frame da ação.

## Unreal (Blueprint ou C++)

- Importe o FBX como Static Mesh (ou Skeletal Mesh se tiver esqueleto); confira **Import Uniform Scale** (1 m = 100 unidades).
- Colisão: gere uma **Simple Collision** (caixa/cápsula) no editor do mesh.
- Peça móvel: um `SceneComponent` na articulação como pai das peças; anime a rotação com Timeline.
- Interação: `Box Collision` com `OnComponentBeginOverlap` e uma ação do Enhanced Input.
- Som: `Play Sound at Location` no mesmo evento da ação.

## Three.js (web)

- `GLTFLoader` para carregar; meça com `new THREE.Box3().setFromObject(modelo)` e ajuste `modelo.scale`.
- Física (se houver): Rapier ou cannon-es com formas simples.
- Peça móvel: um `THREE.Group` na articulação como pai das peças; gire `group.rotation`.
- Som: `THREE.PositionalAudio` disparado no clique/tecla.

## Roblox (Luau)

- Importe pelo **3D Importer**; ajuste o tamanho em studs (1 stud ≈ 0,28 m).
- Colisão: `CollisionFidelity = Box` na `MeshPart`.
- Peça móvel: `Motor6D` ou `HingeConstraint` no ponto da articulação.
- Interação: `ProximityPrompt`; som com `Sound:Play()` no `Triggered`.
