
--==================================================
-- xX_Xx HUB VIP | ROUBE UM OVO
-- Interface própria - Roblox Mobile
--==================================================

local Players = game:GetService("Players")
local TweenService = game:GetService("TweenService")
local UserInputService = game:GetService("UserInputService")

local player = Players.LocalPlayer
local playerGui = player:WaitForChild("PlayerGui")

local GUI = Instance.new("ScreenGui")
GUI.Name = "xX_Xx_Hub"
GUI.ResetOnSpawn = false
GUI.Parent = playerGui

local Main = Instance.new("Frame")
Main.Size = UDim2.new(0, 520, 0, 330)
Main.Position = UDim2.new(0.5, -260, 0.5, -165)
Main.BackgroundColor3 = Color3.fromRGB(12, 12, 12)
Main.BorderSizePixel = 0
Main.Parent = GUI

Instance.new("UICorner", Main).CornerRadius = UDim.new(0, 12)

-- PAPEL DE PAREDE
local Wallpaper = Instance.new("ImageLabel")
Wallpaper.Size = UDim2.new(1, 0, 1, 0)
Wallpaper.BackgroundTransparency = 1
Wallpaper.Image = "rbxassetid://116269572976664"
Wallpaper.ImageTransparency = 0.35
Wallpaper.ScaleType = Enum.ScaleType.Crop
Wallpaper.Parent = Main

local Overlay = Instance.new("Frame")
Overlay.Size = UDim2.new(1, 0, 1, 0)
Overlay.BackgroundColor3 = Color3.fromRGB(0, 0, 0)
Overlay.BackgroundTransparency = 0.3
Overlay.Parent = Wallpaper

-- TITULO
local Title = Instance.new("TextLabel")
Title.Size = UDim2.new(1, 0, 0, 42)
Title.BackgroundTransparency = 1
Title.Text = "xX_Xx HUB VIP"
Title.TextColor3 = Color3.new(1, 1, 1)
Title.TextSize = 23
Title.Font = Enum.Font.GothamBold
Title.Parent = Main

-- ABAS NA DIREITA
local Tabs = Instance.new("Frame")
Tabs.Size = UDim2.new(0, 125, 1, -55)
Tabs.Position = UDim2.new(1, -130, 0, 48)
Tabs.BackgroundTransparency = 1
Tabs.Parent = Main

local TabLayout = Instance.new("UIListLayout")
TabLayout.Padding = UDim.new(0, 5)
TabLayout.Parent = Tabs

-- CONTEÚDO CENTRAL
local Content = Instance.new("Frame")
Content.Size = UDim2.new(1, -145, 1, -55)
Content.Position = UDim2.new(0, 10, 0, 48)
Content.BackgroundColor3 = Color3.fromRGB(20, 20, 20)
Content.BackgroundTransparency = 0.2
Content.Parent = Main

local function makeButton(name, callback)
    local Button = Instance.new("TextButton")
    Button.Size = UDim2.new(1, -15, 0, 38)
    Button.BackgroundColor3 = Color3.fromRGB(35, 35, 35)
    Button.TextColor3 = Color3.new(1, 1, 1)
    Button.Text = name .. " : OFF"
    Button.Font = Enum.Font.GothamBold
    Button.TextSize = 13
    Button.Parent = Content

    Instance.new("UICorner", Button).CornerRadius =
        UDim.new(0, 7)

    local enabled = false

    Button.MouseButton1Click:Connect(function()
        enabled = not enabled
        Button.Text = name .. (enabled and " : ON" or " : OFF")
        Button.BackgroundColor3 = enabled
            and Color3.fromRGB(30, 120, 65)
            or Color3.fromRGB(35, 35, 35)

        if callback then
            callback(enabled)
        end
    end)
end

local function clearContent()
    for _, v in pairs(Content:GetChildren()) do
        if v:IsA("TextButton") then
            v:Destroy()
        end
    end
end

local function createTab(name, buttons)
    local Tab = Instance.new("TextButton")
    Tab.Size = UDim2.new(1, 0, 0, 36)
    Tab.BackgroundColor3 = Color3.fromRGB(35, 35, 35)
    Tab.TextColor3 = Color3.new(1, 1, 1)
    Tab.Text = name
    Tab.Font = Enum.Font.GothamBold
    Tab.TextSize = 12
    Tab.Parent = Tabs

    Instance.new("UICorner", Tab).CornerRadius =
        UDim.new(0, 7)

    Tab.MouseButton1Click:Connect(function()
        clearContent()

        for _, item in ipairs(buttons) do
            makeButton(item)
        end

        local layout = Instance.new("UIListLayout")
        layout.Padding = UDim.new(0, 7)
        layout.Parent = Content
    end)
end

createTab("🥚 Ovos", {
    "Roubar melhor ovo",
    "Detectar animais",
    "Roubo automático"
})

createTab("🐔 Galinha", {
    "Auto evento galinha",
    "Auto Farm"
})

createTab("⚡ Movimento", {
    "Velocidade extrema",
    "Retornar à base"
})

createTab("🛡️ Proteção", {
    "Invisibilidade",
    "Detector de jogadores",
    "Defesa automática"
})

createTab("⚙️ Configurações", {
    "Fechar painel"
})

-- ARRASTAR JANELA
local dragging = false
local dragStart, startPos

Title.InputBegan:Connect(function(input)
    if input.UserInputType == Enum.UserInputType.Touch
    or input.UserInputType == Enum.UserInputType.MouseButton1 then
        dragging = true
        dragStart = input.Position
        startPos = Main.Position

        input.Changed:Connect(function()
            if input.UserInputState == Enum.UserInputState.End then
                dragging = false
            end
        end)
    end
end)

UserInputService.InputChanged:Connect(function(input)
    if dragging and (
        input.UserInputType == Enum.UserInputType.Touch
        or input.UserInputType == Enum.UserInputType.MouseMovement
    ) then
        local delta = input.Position - dragStart
        Main.Position = UDim2.new(
            startPos.X.Scale,
            startPos.X.Offset + delta.X,
            startPos.Y.Scale,
            startPos.Y.Offset + delta.Y
        )
    end
end)

-- BOTÃO FLUTUANTE
local Float = Instance.new("ImageButton")
Float.Size = UDim2.new(0, 55, 0, 55)
Float.Position = UDim2.new(0, 20, 0.5, 0)
Float.Image = "rbxassetid://116269572976664"
Float.BackgroundColor3 = Color3.fromRGB(15, 15, 15)
Float.Parent = GUI

Instance.new("UICorner", Float).CornerRadius =
    UDim.new(1, 0)

Float.MouseButton1Click:Connect(function()
    Main.Visible = not Main.Visible
end)

print("[xX_Xx Hub] Interface carregada!")
