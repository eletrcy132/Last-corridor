-- debug_godmode.lua
-- Uso: require este módulo no seu código de jogador/entidade em um jogo single-player/local.
-- ATENÇÃO: projetado para aprendizado / uso em seus próprios projetos. Não use para trapacear online.

local DebugGodMode = {}
DebugGodMode.__index = DebugGodMode

-- Cria um controller de god mode para uma entidade (objeto 'player' esperado ter: health, maxHealth, events)
-- player: tabela/objeto que representa o jogador no seu jogo
function DebugGodMode.new(player)
    assert(player, "player necessário")
    local self = setmetatable({}, DebugGodMode)
    self.player = player
    self.god_mode = false
    -- armazena handler original (se houver) para possível restauração
    self._original_take_damage = player.take_damage
    return self
end

-- Ativa ou desativa o modo invencível
function DebugGodMode:set(enabled)
    self.god_mode = enabled and true or false
end

-- Função que neutraliza dano; deve ser ligada ao sistema de dano do seu jogo
-- Exemplo de integração: chamar player:apply_damage(amount, source)
function DebugGodMode:apply_damage(amount, source)
    if self.god_mode then
        -- Ignora o dano e opcionalmente registra para debugging
        print(("DebugGodMode: dano bloqueado (%s)"):format(tostring(amount)))
        return false -- sinaliza que dano foi consumido/evitado
    else
        -- Passa adiante para handler original (se existir) ou aplica dano padrão
        if type(self._original_take_damage) == "function" then
            return self._original_take_damage(self.player, amount, source)
        else
            -- comportamento padrão simples:
            self.player.health = (self.player.health or self.player.maxHealth or 100) - (amount or 0)
            if self.player.health < 0 then self.player.health = 0 end
            return true -- sinaliza que dano foi aplicado
        end
    end
end

-- Integração simples: sobrescreve o método take_damage do player para passar pelo módulo
-- Somente faça isso em código que você controla!
function DebugGodMode:install_hook()
    local player = self.player
    -- guarda original (já guardado no new, mas asseguramos)
    if not self._original_take_damage then
        self._original_take_damage = player.take_damage
    end

    local me = self
    player.take_damage = function(p, amount, source)
        -- delega para o controller
        return me:apply_damage(amount, source)
    end
end

-- Restaura comportamento original do player
function DebugGodMode:uninstall_hook()
    if self._original_take_damage then
        self.player.take_damage = self._original_take_damage
        self._original_take_damage = nil
    end
end

return DebugGodMode
