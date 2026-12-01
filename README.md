-- SAVANA STORE
-- Tela de acesso e menu principal

local Players = game:GetService("Players")
local player = Players.LocalPlayer

local CORRECT_CODE = "N7#vQ92@Lm4X!8pK"

local purple = Color3.fromRGB(155, 90, 220)
local dark = Color3.fromRGB(17, 13, 24)
local panel = Color3.fromRGB(35, 26, 46)
local white = Color3.fromRGB(255, 255, 255)

local gui = Instance.new("ScreenGui")
gui.Name = "SavanaStore"
gui.ResetOnSpawn = false
gui.Parent = player:WaitForChild("PlayerGui")

local function create(class, properties, parent)
    local object = Instance.new(class)
    for property, value in pairs(properties) do
        object[property] = value
    end
    object.Parent = parent
    return object
end

local function round(object)
    create("UICorner", {
        CornerRadius = UDim.new(0, 10)
    }, object)
end

-- TELA DE LOGIN

local login = create("Frame", {
    Size = UDim2.fromOffset(310, 220),
    Position = UDim2.new(0.5, -155, 0.5, -110),
    BackgroundColor3 = dark,
    BorderSizePixel = 0
}, gui)
round(login)

create("UIStroke", {
    Color = purple,
    Thickness = 2
}, login)

create("TextLabel", {
    Size = UDim2.new(1, 0, 0, 65),
    BackgroundTransparency = 1,
    Text = "SAVANA STORE",
    TextColor3 = white,
    TextSize = 25,
    Font = Enum.Font.GothamBold
}, login)

local input = create("TextBox", {
    Size = UDim2.new(1, -30, 0, 42),
    Position = UDim2.fromOffset(15, 80),
    BackgroundColor3 = panel,
    TextColor3 = white,
    PlaceholderText = "Digite seu código de acesso",
    PlaceholderColor3 = Color3.fromRGB(170, 160, 180),
    Text = "",
    TextSize = 13,
    Font = Enum.Font.Gotham,
    ClearTextOnFocus = false
}, login)
round(input)

local enter = create("TextButton", {
    Size = UDim2.new(1, -30, 0, 40),
    Position = UDim2.fromOffset(15, 135),
    BackgroundColor3 = purple,
    Text = "ENTRAR",
    TextColor3 = white,
    TextSize = 15,
    Font = Enum.Font.GothamBold
}, login)
round(enter)

local message = create("TextLabel", {
    Size = UDim2.new(1, -20, 0, 25),
    Position = UDim2.fromOffset(10, 180),
    BackgroundTransparency = 1,
    Text = "",
    TextColor3 = Color3.fromRGB(255, 90, 90),
    TextSize = 12,
    Font = Enum.Font.Gotham
}, login)

-- MENU PRINCIPAL

local function openMenu()
    local menu = create("Frame", {
        Size = UDim2.fromOffset(310, 300),
        Position = UDim2.new(0.5, -155, 0.5, -150),
        BackgroundColor3 = dark,
        BorderSizePixel = 0
    }, gui)
    round(menu)

    create("UIStroke", {
        Color = purple,
        Thickness = 2
    }, menu)

    create("TextLabel", {
        Size = UDim2.new(1, 0, 0, 55),
        BackgroundTransparency = 1,
        Text = "SAVANA HUB",
        TextColor3 = white,
        TextSize = 23,
        Font = Enum.Font.GothamBold
    }, menu)

    local function menuButton(text, y)
        local b = create("TextButton", {
            Size = UDim2.new(1, -24, 0, 42),
            Position = UDim2.fromOffset(12, y),
            BackgroundColor3 = panel,
            Text = text,
            TextColor3 = white,
            TextSize = 13,
            Font = Enum.Font.GothamBold
        }, menu)
        round(b)
        return b
    end

    menuButton("SPEED: ON / OFF", 65)
    menuButton("FARM CATARATAS DE SIMBA", 115)
    menuButton("FARM NO RIO MAIS PRÓXIMO", 165)
    menuButton("AUTO FARM: ON / OFF", 215)

    create("TextLabel", {
        Size = UDim2.new(1, -20, 0, 25),
        Position = UDim2.fromOffset(10, 265),
        BackgroundTransparency = 1,
        Text = "SAVANA STORE",
        TextColor3 = purple,
        TextSize = 11,
        Font = Enum.Font.GothamBold
    }, menu)
end

enter.MouseButton1Click:Connect(function()
    if input.Text == CORRECT_CODE then
        login:Destroy()
        openMenu()
    else
        message.Text = "Código incorreto!"
        input.Text = ""
    end
end)
