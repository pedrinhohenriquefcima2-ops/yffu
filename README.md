local Players = game:GetService("Players")
local LocalPlayer = Players.LocalPlayer
local Workspace = game:GetService("Workspace")
local PlayerGui = LocalPlayer:WaitForChild("PlayerGui")

local ESP_COLOR = Color3.fromRGB(0, 255, 0)
local OUTLINE_COLOR = Color3.fromRGB(0, 0, 0)

local ESP_ENABLED = false
local ESP_HIGHLIGHTS = {}

local function aplicarESPJogador(player)
    if not player.Character or ESP_HIGHLIGHTS[player] then return end
    local highlight = Instance.new("Highlight")
    highlight.Name = "PlayerESP"
    highlight.Adornee = player.Character
    highlight.FillColor = ESP_COLOR
    highlight.OutlineColor = OUTLINE_COLOR
    highlight.FillTransparency = 0.5
    highlight.OutlineTransparency = 0
    highlight.DepthMode = Enum.HighlightDepthMode.AlwaysOnTop
    highlight.Parent = PlayerGui
    ESP_HIGHLIGHTS[player] = highlight
end

local function removerESPJogador(player)
    if ESP_HIGHLIGHTS[player] then
        ESP_HIGHLIGHTS[player]:Destroy()
        ESP_HIGHLIGHTS[player] = nil
    end
end

local function atualizarESP()
    for _, player in pairs(Players:GetPlayers()) do
        if player ~= LocalPlayer then
            if ESP_ENABLED then
                aplicarESPJogador(player)
            else
                removerESPJogador(player)
            end
        end
    end
end

Players.PlayerAdded:Connect(function(player)
    player.CharacterAdded:Connect(function()
        task.wait(0.5)
        if ESP_ENABLED then
            aplicarESPJogador(player)
        end
    end)
end)

Players.PlayerRemoving:Connect(function(player)
    removerESPJogador(player)
end)

local ScreenGui = Instance.new("ScreenGui")
ScreenGui.Name = "AdminHub"
ScreenGui.Parent = PlayerGui

local Frame = Instance.new("Frame")
Frame.Size = UDim2.new(0, 250, 0, 150)
Frame.Position = UDim2.new(0, 20, 0, 20)
Frame.BackgroundColor3 = Color3.fromRGB(30, 30, 30)
Frame.BorderSizePixel = 0
Frame.Parent = ScreenGui

local UIListLayout = Instance.new("UIListLayout")
UIListLayout.Padding = UDim.new(0, 10)
UIListLayout.FillDirection = Enum.FillDirection.Vertical
UIListLayout.HorizontalAlignment = Enum.HorizontalAlignment.Center
UIListLayout.VerticalAlignment = Enum.VerticalAlignment.Top
UIListLayout.Parent = Frame

local function criarBotao(texto, callback)
    local btn = Instance.new("TextButton")
    btn.Size = UDim2.new(0, 220, 0, 40)
    btn.BackgroundColor3 = Color3.fromRGB(70, 70, 70)
    btn.TextColor3 = Color3.fromRGB(255, 255, 255)
    btn.Font = Enum.Font.GothamBold
    btn.TextSize = 18
    btn.Text = texto
    btn.Parent = Frame
    btn.MouseButton1Click:Connect(callback)
end

criarBotao("Toggle ESP Jogadores", function()
    ESP_ENABLED = not ESP_ENABLED
    atualizarESP()
end)

criarBotao("Remover todos ESP", function()
    ESP_ENABLED = false
    atualizarESP()
end)

criarBotao("Fechar Hub", function()
    ScreenGui:Destroy()
end)
