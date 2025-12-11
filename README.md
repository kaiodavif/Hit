--=====================================================
-- CONFIGURAÇÕES
--=====================================================
local QUANT_BOLAS = 15
local VEL_BOLAS = 5
local TEMPO_BARRA = 10 -- 10 segundos LENTO
local COR_ROXO = Color3.fromRGB(160, 0, 255)
local ID_GORRO = "rbxassetid://15324549377" -- gorro pequeno
local NOME_HUB = "Hit Hub"
--=====================================================

local player = game.Players.LocalPlayer
local dias = player.AccountAge

--=====================================================
-- GUI PRINCIPAL (APARECE IMEDIATO)
--=====================================================
local gui = Instance.new("ScreenGui")
gui.IgnoreGuiInset = true
gui.DisplayOrder = 999999
gui.Parent = player.PlayerGui

local fundo = Instance.new("Frame")
fundo.Size = UDim2.new(1,0,1,0)
fundo.BackgroundColor3 = Color3.new(0,0,0)
fundo.Parent = gui

--=====================================================
-- FUNÇÃO GORRO PEQUENO
--=====================================================
local function CriarGorro(parent, size)
    local g = Instance.new("ImageLabel")
    g.Size = UDim2.new(0, size, 0, size)
    g.BackgroundTransparency = 1
    g.Image = ID_GORRO
    g.ZIndex = 10
    g.Parent = parent
    return g
end

--=====================================================
-- CAIXA CENTRAL
--=====================================================
local caixa = Instance.new("Frame")
caixa.Size = UDim2.new(0, 500, 0, 170)
caixa.Position = UDim2.new(0.5, -250, 0.5, -85)
caixa.BackgroundColor3 = Color3.fromRGB(20,20,20)
caixa.BackgroundTransparency = 0.12
caixa.BorderSizePixel = 0
caixa.Parent = fundo

local uiC = Instance.new("UICorner")
uiC.CornerRadius = UDim.new(0,16)
uiC.Parent = caixa

-- GORROS NOS CANTOS
local g1 = CriarGorro(caixa, 30)
g1.Position = UDim2.new(0, -6, 0, -6)

local g2 = CriarGorro(caixa, 30)
g2.Position = UDim2.new(1, -25, 0, -6)

--=====================================================
-- TÍTULO
--=====================================================
local titulo = Instance.new("TextLabel")
titulo.Size = UDim2.new(1,0,0,35)
titulo.Position = UDim2.new(0,0,0,10)
titulo.BackgroundTransparency = 1
titulo.Text = NOME_HUB
titulo.TextColor3 = COR_ROXO
titulo.Font = Enum.Font.GothamBlack
titulo.TextScaled = true
titulo.Parent = caixa

--=====================================================
-- TEXTO CARREGANDO
--=====================================================
local carregar = Instance.new("TextLabel")
carregar.Size = UDim2.new(1,0,0,30)
carregar.Position = UDim2.new(0,0,0.55,0)
carregar.BackgroundTransparency = 1
carregar.Text = "Carregando dados... ("..dias.." dias de conta)"
carregar.TextColor3 = Color3.new(1,1,1)
carregar.Font = Enum.Font.Gotham
carregar.TextScaled = true
carregar.Parent = caixa

--=====================================================
-- BARRA MENOR
--=====================================================
local barraBG = Instance.new("Frame")
barraBG.Size = UDim2.new(0.9,0,0,20)
barraBG.Position = UDim2.new(0.05,0,0.78,0)
barraBG.BackgroundColor3 = Color3.fromRGB(60,60,60)
barraBG.BackgroundTransparency = 0.35
barraBG.BorderSizePixel = 0
barraBG.Parent = caixa

local uiBBG = Instance.new("UICorner")
uiBBG.CornerRadius = UDim.new(0,10)
uiBBG.Parent = barraBG

local gBarra = CriarGorro(barraBG, 18)
gBarra.Position = UDim2.new(-0.15,0,-0.4,0)

local barra = Instance.new("Frame")
barra.Size = UDim2.new(0,0,1,0)
barra.BackgroundColor3 = COR_ROXO
barra.BorderSizePixel = 0
barra.Parent = barraBG

local uiB = Instance.new("UICorner")
uiB.CornerRadius = UDim.new(0,10)
uiB.Parent = barra

--=====================================================
-- ANIMAÇÃO LENTA (10 SEGUNDOS)
--=====================================================
task.spawn(function()
    for i = 1, 100 do
        barra:TweenSize(
            UDim2.new(i/100,0,1,0),
            Enum.EasingDirection.Out,
            Enum.EasingStyle.Linear,
            TEMPO_BARRA/100,
            true
        )
        task.wait(TEMPO_BARRA/100)
    end

    gui:Destroy()
end)

--=====================================================
-- CRIAÇÃO DAS BOLINHAS (SEPARADAS)
--=====================================================
task.wait(0.3) -- agora a interface NÃO atrasa

local function CriarBolinha()
    local size = math.random(6, 10)

    local b = Instance.new("Frame")
    b.Size = UDim2.new(0, size, 0, size)
    b.Position = UDim2.new(-0.1, 0, math.random(), 0)
    b.BackgroundColor3 = COR_ROXO
    b.BorderSizePixel = 0
    b.ZIndex = 5
    b.Parent = fundo

    local ui = Instance.new("UICorner")
    ui.CornerRadius = UDim.new(1,0)
    ui.Parent = b

    -- mini gorro
    local g = CriarGorro(b, size + 3)
    g.Position = UDim2.new(-0.3, 0, -0.3, 0)

    -- loop eterno
    task.spawn(function()
        while b.Parent do
            b:TweenPosition(
                UDim2.new(1.2,0, b.Position.Y.Scale, 0),
                Enum.EasingDirection.Out,
                Enum.EasingStyle.Linear,
                VEL_BOLAS,
                true
            )
            task.wait(VEL_BOLAS)
            b.Position = UDim2.new(-0.15, 0, math.random(), 0)
            task.wait(0.2)
        end
    end)
end

for i = 1, QUANT_BOLAS do
    task.wait(0.25)
    CriarBolinha()
end
