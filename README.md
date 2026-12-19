
-- LUCKY SPINS - VOLLEYBALL LEGENDS
-- Interface demonstrativa para cliente Roblox

local Players = game:GetService("Players")
local player = Players.LocalPlayer

local styles = {
    "Kageyama",
    "Hinata",
    "Ushijima",
    "Oikawa",
    "Bokuto",
    "Sakusa"
}

local selected = 1

local gui = Instance.new("ScreenGui")
gui.Name = "LuckySpins"
gui.ResetOnSpawn = false
gui.Parent = player:WaitForChild("PlayerGui")

local frame = Instance.new("Frame")
frame.Size = UDim2.fromOffset(310, 360)
frame.Position = UDim2.new(0.5, -155, 0.5, -180)
frame.BackgroundColor3 = Color3.fromRGB(25, 25, 38)
frame.Parent = gui

Instance.new("UICorner", frame).CornerRadius =
    UDim.new(0, 12)

local function label(text, y, height)
    local obj = Instance.new("TextLabel")
    obj.Size = UDim2.new(1, -20, 0, height)
    obj.Position = UDim2.fromOffset(10, y)
    obj.BackgroundTransparency = 1
    obj.TextColor3 = Color3.new(1, 1, 1)
    obj.TextScaled = true
    obj.Text = text
    obj.Parent = frame
    return obj
end

local function button(text, y)
    local obj = Instance.new("TextButton")
    obj.Size = UDim2.new(1, -20, 0, 40)
    obj.Position = UDim2.fromOffset(10, y)
    obj.BackgroundColor3 = Color3.fromRGB(90, 65, 190)
    obj.TextColor3 = Color3.new(1, 1, 1)
    obj.TextScaled = true
    obj.Text = text
    obj.Parent = frame

    Instance.new("UICorner", obj).CornerRadius =
        UDim.new(0, 8)

    return obj
end

label("LUCKY SPINS", 10, 40)
label("VOLLEYBALL LEGENDS", 48, 25)

local styleButton = button("Estilo: " .. styles[selected], 85)

styleButton.MouseButton1Click:Connect(function()
    selected = selected % #styles + 1
    styleButton.Text = "Estilo: " .. styles[selected]
end)

label("Quantidade de Lucky Spins:", 135, 30)

local input = Instance.new("TextBox")
input.Size = UDim2.new(1, -20, 0, 40)
input.Position = UDim2.fromOffset(10, 170)
input.PlaceholderText = "Digite seus spins"
input.Text = ""
input.TextScaled = true
input.Parent = frame

local result = label("Aguardando análise...", 220, 55)
result.TextWrapped = true

local analyze = button("ANALISAR", 280)

analyze.MouseButton1Click:Connect(function()
    local spins = tonumber(input.Text)

    if not spins or spins < 0 then
        result.Text = "Digite uma quantidade válida!"
        return
    end

    result.Text =
        "Estilo escolhido: " .. styles[selected] ..
        "\nLucky Spins: " .. spins ..
        "\nResultado futuro indisponível."
end)

local close = button("FECHAR", 325)

close.MouseButton1Click:Connect(function()
    gui:Destroy()
end)
