# Marquinhos-hub
O melhor script de blox fruits contendo: auto Farm auto Sea beast trial e muito mais!!
-- [[ CONFIGURAÇÃO MARQUINHOS HUB ]] --
local NomeHub = "Marquinhos Hub"
local LogoMarquinhos = "rbxassetid://34615708803"

-- Função para forçar a troca da logo e do nome
task.spawn(function()
    while task.wait(0.5) do
        for _, gui in pairs(game:GetService("CoreGui"):GetDescendants()) do
            -- Troca os textos antigos pelo nome do seu Hub
            if gui:IsA("TextLabel") and (gui.Text:find("LongHiHi") or gui.Text:find("Hub")) then
                gui.Text = NomeHub
                gui.TextColor3 = Color3.fromRGB(255, 0, 0) -- Deixa o texto vermelho
            end
            
            -- Troca a "bola" / logo antiga pela do Marquinhos
            if gui:IsA("ImageLabel") then
                -- Se for a logo de abertura ou o ícone flutuante, ele substitui
                if gui.Name:lower():find("logo") or gui.Name:lower():find("loading") or gui.Name:lower():find("icon") then
                    gui.Image = LogoMarquinhos
                    gui.ScaleType = Enum.ScaleType.Fit
                end
            end
        end
    end
end)

-- Carrega o script base que você enviou
loadstring(game:HttpGet("https://raw.githubusercontent.com/longhihilonghihi-hub/Devs-LongHiHiV2/refs/heads/main/MainV2.txt"))()

-- Aviso de inicialização
game:GetService("StarterGui"):SetCore("SendNotification", {
    Title = "Marquinhos Hub",
    Text = "Velocidade, eu sou a velocidade! Kachow!",
    Icon = LogoMarquinhos,
    Duration = 5
})
