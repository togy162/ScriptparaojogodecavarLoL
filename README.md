-- Script de GUI Móvel para Loop de Cavar + Auto Vender
local Players = game:GetService("Players")
local TweenService = game:GetService("TweenService")
local ReplicatedStorage = game:GetService("ReplicatedStorage")
local player = Players.LocalPlayer
local playerGui = player:WaitForChild("PlayerGui")

-- Variáveis de controle
local isLooping = false
local loopConnection = nil
local sellConnection = nil
local lastSellTime = 0
local SELL_INTERVAL = 30 -- segundos

-- Criar ScreenGui
local screenGui = Instance.new("ScreenGui")
screenGui.Name = "CavarLoopGui"
screenGui.ResetOnSpawn = false
screenGui.ZIndexBehavior = Enum.ZIndexBehavior.Sibling
screenGui.Parent = playerGui

-- Frame principal (móvel e bonito)
local mainFrame = Instance.new("Frame")
mainFrame.Name = "MainFrame"
mainFrame.Size = UDim2.new(0, 280, 0, 180)
mainFrame.Position = UDim2.new(0.5, -140, 0.5, -90)
mainFrame.BackgroundColor3 = Color3.fromRGB(30, 30, 40)
mainFrame.BorderSizePixel = 0
mainFrame.Parent = screenGui

-- Adicionar sombra e cantos arredondados
local uiCorner = Instance.new("UICorner")
uiCorner.CornerRadius = UDim.new(0, 12)
uiCorner.Parent = mainFrame

local uiStroke = Instance.new("UIStroke")
uiStroke.Color = Color3.fromRGB(60, 60, 80)
uiStroke.Thickness = 2
uiStroke.Parent = mainFrame

-- Gradiente de fundo
local uiGradient = Instance.new("UIGradient")
uiGradient.Color = ColorSequence.new{
    ColorSequenceKeypoint.new(0, Color3.fromRGB(40, 40, 55)),
    ColorSequenceKeypoint.new(1, Color3.fromRGB(25, 25, 35))
}
uiGradient.Rotation = 45
uiGradient.Parent = mainFrame

-- Título
local titleLabel = Instance.new("TextLabel")
titleLabel.Name = "Title"
titleLabel.Size = UDim2.new(1, -20, 0, 35)
titleLabel.Position = UDim2.new(0, 10, 0, 10)
titleLabel.BackgroundTransparency = 1
titleLabel.Text = "⛏️ Loop Cavar + Auto Vender"
titleLabel.TextColor3 = Color3.fromRGB(255, 255, 255)
titleLabel.TextSize = 16
titleLabel.Font = Enum.Font.GothamBold
titleLabel.TextXAlignment = Enum.TextXAlignment.Left
titleLabel.Parent = mainFrame

-- Status Label Cavar
local statusLabel = Instance.new("TextLabel")
statusLabel.Name = "Status"
statusLabel.Size = UDim2.new(1, -20, 0, 22)
statusLabel.Position = UDim2.new(0, 10, 0, 50)
statusLabel.BackgroundTransparency = 1
statusLabel.Text = "Cavar: Desativado"
statusLabel.TextColor3 = Color3.fromRGB(200, 200, 200)
statusLabel.TextSize = 13
statusLabel.Font = Enum.Font.Gotham
statusLabel.TextXAlignment = Enum.TextXAlignment.Left
statusLabel.Parent = mainFrame

-- Status Label Vender
local sellStatusLabel = Instance.new("TextLabel")
sellStatusLabel.Name = "SellStatus"
sellStatusLabel.Size = UDim2.new(1, -20, 0, 22)
sellStatusLabel.Position = UDim2.new(0, 10, 0, 72)
sellStatusLabel.BackgroundTransparency = 1
sellStatusLabel.Text = "Vender: Aguardando..."
sellStatusLabel.TextColor3 = Color3.fromRGB(200, 200, 200)
sellStatusLabel.TextSize = 13
sellStatusLabel.Font = Enum.Font.Gotham
sellStatusLabel.TextXAlignment = Enum.TextXAlignment.Left
sellStatusLabel.Parent = mainFrame

-- Timer Label
local timerLabel = Instance.new("TextLabel")
timerLabel.Name = "Timer"
timerLabel.Size = UDim2.new(1, -20, 0, 18)
timerLabel.Position = UDim2.new(0, 10, 0, 150)
timerLabel.BackgroundTransparency = 1
timerLabel.Text = "Próxima venda em: --"
timerLabel.TextColor3 = Color3.fromRGB(150, 150, 150)
timerLabel.TextSize = 11
timerLabel.Font = Enum.Font.Gotham
timerLabel.TextXAlignment = Enum.TextXAlignment.Center
timerLabel.Parent = mainFrame

-- Botão de Toggle
local toggleButton = Instance.new("TextButton")
toggleButton.Name = "ToggleButton"
toggleButton.Size = UDim2.new(1, -20, 0, 38)
toggleButton.Position = UDim2.new(0, 10, 0, 105)
toggleButton.BackgroundColor3 = Color3.fromRGB(220, 50, 50)
toggleButton.Text = "▶️ INICIAR"
toggleButton.TextColor3 = Color3.fromRGB(255, 255, 255)
toggleButton.TextSize = 15
toggleButton.Font = Enum.Font.GothamBold
toggleButton.BorderSizePixel = 0
toggleButton.Parent = mainFrame

local buttonCorner = Instance.new("UICorner")
buttonCorner.CornerRadius = UDim.new(0, 8)
buttonCorner.Parent = toggleButton

-- Tornar a GUI móvel
local dragging = false
local dragInput, mousePos, framePos

local function update(input)
    local delta = input.Position - mousePos
    mainFrame.Position = UDim2.new(
        framePos.X.Scale, framePos.X.Offset + delta.X,
        framePos.Y.Scale, framePos.Y.Offset + delta.Y
    )
end

mainFrame.InputBegan:Connect(function(input)
    if input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.Touch then
        dragging = true
        mousePos = input.Position
        framePos = mainFrame.Position
        
        input.Changed:Connect(function()
            if input.UserInputState == Enum.UserInputState.End then
                dragging = false
            end
        end)
    end
end)

mainFrame.InputChanged:Connect(function(input)
    if input.UserInputType == Enum.UserInputType.MouseMovement or input.UserInputType == Enum.UserInputType.Touch then
        dragInput = input
    end
end)

game:GetService("UserInputService").InputChanged:Connect(function(input)
    if input == dragInput and dragging then
        update(input)
    end
end)

-- Função para executar o comando de cavar
local function executarCavar()
    local args = {"finish"}
    ReplicatedStorage:WaitForChild("DigControl"):FireServer(unpack(args))
end

-- Função para vender itens
local function executarVender()
    local args = {"ALL"}
    ReplicatedStorage:WaitForChild("SellItem"):FireServer(unpack(args))
    sellStatusLabel.Text = "Vender: Vendido! 💰"
    sellStatusLabel.TextColor3 = Color3.fromRGB(255, 215, 0)
    wait(1)
    sellStatusLabel.TextColor3 = Color3.fromRGB(80, 255, 120)
end

-- Função de Toggle do Loop
local function toggleLoop()
    isLooping = not isLooping
    
    if isLooping then
        -- Ativar loop
        toggleButton.BackgroundColor3 = Color3.fromRGB(50, 220, 80)
        toggleButton.Text = "⏸️ PARAR"
        statusLabel.Text = "Cavar: Ativo ✅"
        statusLabel.TextColor3 = Color3.fromRGB(80, 255, 120)
        sellStatusLabel.Text = "Vender: Ativo ✅"
        sellStatusLabel.TextColor3 = Color3.fromRGB(80, 255, 120)
        
        -- Animação de botão
        TweenService:Create(toggleButton, TweenInfo.new(0.2), {BackgroundColor3 = Color3.fromRGB(40, 200, 70)}):Play()
        
        -- Resetar tempo de venda
        lastSellTime = tick()
        
        -- Iniciar loop de cavar
        loopConnection = game:GetService("RunService").Heartbeat:Connect(function()
            executarCavar()
        end)
        
        -- Iniciar loop de venda
        sellConnection = game:GetService("RunService").Heartbeat:Connect(function()
            local currentTime = tick()
            local timeSinceLastSell = currentTime - lastSellTime
            local timeUntilNextSell = SELL_INTERVAL - timeSinceLastSell
            
            if timeSinceLastSell >= SELL_INTERVAL then
                executarVender()
                lastSellTime = currentTime
            else
                timerLabel.Text = string.format("Próxima venda em: %ds", math.ceil(timeUntilNextSell))
            end
        end)
    else
        -- Desativar loop
        toggleButton.BackgroundColor3 = Color3.fromRGB(220, 50, 50)
        toggleButton.Text = "▶️ INICIAR"
        statusLabel.Text = "Cavar: Desativado"
        statusLabel.TextColor3 = Color3.fromRGB(200, 200, 200)
        sellStatusLabel.Text = "Vender: Aguardando..."
        sellStatusLabel.TextColor3 = Color3.fromRGB(200, 200, 200)
        timerLabel.Text = "Próxima venda em: --"
        
        -- Animação de botão
        TweenService:Create(toggleButton, TweenInfo.new(0.2), {BackgroundColor3 = Color3.fromRGB(200, 40, 40)}):Play()
        
        -- Parar loops
        if loopConnection then
            loopConnection:Disconnect()
            loopConnection = nil
        end
        if sellConnection then
            sellConnection:Disconnect()
            sellConnection = nil
        end
    end
end

-- Conectar botão
toggleButton.MouseButton1Click:Connect(toggleLoop)

-- Efeito hover no botão
toggleButton.MouseEnter:Connect(function()
    TweenService:Create(toggleButton, TweenInfo.new(0.2), {Size = UDim2.new(1, -15, 0, 40)}):Play()
end)

toggleButton.MouseLeave:Connect(function()
    TweenService:Create(toggleButton, TweenInfo.new(0.2), {Size = UDim2.new(1, -20, 0, 38)}):Play()
end)

print("✅ GUI Loop Cavar + Auto Vender carregada com sucesso!")
print("⛏️ Cava automaticamente")
print("💰 Vende tudo a cada 30 segundos")
