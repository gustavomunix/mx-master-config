# logitech-config

Configuração pessoal do [logiops](https://github.com/PixlOne/logiops) para o **Logitech MX Master 3S** no Linux (Fedora + KDE Plasma).

## Mapeamento

| Controle | Ação |
|---|---|
| Roda principal | SmartShift — free-spin ao rolar rápido |
| Rodinha lateral esq/dir | Volume down/up |
| Botão do polegar + gesto ↑ | Maximizar janela (`Meta+↑`) |
| Botão do polegar + gesto ↓ | Restaurar/minimizar (`Meta+↓`) |
| Botão do polegar + gesto ← | Snap esquerda (`Meta+←`) |
| Botão do polegar + gesto → | Snap direita (`Meta+→`) |
| Botão abaixo da wheel | Overview de janelas (`Meta+W`) |
| Botão de trás | Back |
| Botão da frente | Forward |

## Instalação

```bash
# Instalar logiops (Fedora)
sudo dnf install logiops

# Copiar config
sudo cp logid.cfg /etc/logid.cfg

# Habilitar e iniciar o serviço
sudo systemctl enable --now logid
```

## Referência

- [logiops wiki](https://github.com/PixlOne/logiops/wiki/Configuration)
- [Arch Wiki — Logitech MX Master](https://wiki.archlinux.org/title/Logitech_MX_Master)
