--== Hola.random Fps Killer (Versión Mejorada) ==--

local Players = game:GetService("Players")
local TweenService = game:GetService("TweenService")
local player = Players.LocalPlayer

-- Crear GUI principal
local gui = Instance.new("ScreenGui")
gui.Name = "HolaRandomFPSKiller"
gui.ResetOnSpawn = false
gui.ZIndexBehavior = Enum.ZIndexBehavior.Global
gui.Parent = game:GetService("CoreGui") -- Compatible Delta Android

-- Cuadro principal movible
local cuadro = Instance.new("Frame")
cuadro.Size = UDim2.new(0, 300, 0, 180)
cuadro.Position = UDim2.new(0.35, 0, 0.1, 0)
cuadro.BackgroundColor3 = Color3.fromRGB(35, 35, 40)
cuadro.BorderSizePixel = 0
cuadro.Active = true
cuadro.Draggable = true
cuadro.ZIndex = 1
cuadro.Parent = gui

-- Bordes redondeados y arcoíris animado
local corner = Instance.new("UICorner")
corner.CornerRadius = UDim.new(0,12)
corner.Parent = cuadro

local arcoiris = Instance.new("UIGradient")
arcoiris.Color = ColorSequence.new({
    ColorSequenceKeypoint.new(0, Color3.fromRGB(255,0,0)),
    ColorSequenceKeypoint.new(0.2, Color3.fromRGB(255,255,0)),
    ColorSequenceKeypoint.new(0.4, Color3.fromRGB(0,255,0)),
    ColorSequenceKeypoint.new(0.6, Color3.fromRGB(0,255,255)),
    ColorSequenceKeypoint.new(0.8, Color3.fromRGB(0,0,255)),
    ColorSequenceKeypoint.new(1, Color3.fromRGB(255,0,255)),
})
arcoiris.Rotation = 0
arcoiris.Parent = cuadro

-- Animar arcoíris
task.spawn(function()
    while true do
        for i = 0, 360, 1 do
            arcoiris.Rotation = i
            task.wait(0.02)
        end
    end
end)

-- Botón Lag
local boton = Instance.new("TextButton")
boton.Size = UDim2.new(0,200,0,50)
boton.Position = UDim2.new(0.17,0,0.15,0)
boton.BackgroundColor3 = Color3.fromRGB(0,200,255)
boton.Text = "Lag"
boton.TextScaled = true
boton.ZIndex = 2
boton.Parent = cuadro

local botonCorner = Instance.new("UICorner")
botonCorner.CornerRadius = UDim.new(0,10)
botonCorner.Parent = boton

-- Texto de información
local texto = Instance.new("TextLabel")
texto.Size = UDim2.new(0,260,0,70)
texto.Position = UDim2.new(0.07,0,0.55,0)
texto.BackgroundColor3 = Color3.fromRGB(50,50,50)
texto.BorderSizePixel = 0
texto.TextScaled = true
texto.Text = ""
texto.TextColor3 = Color3.fromRGB(255,255,255)
texto.ZIndex = 2
texto.Parent = cuadro

-- Sonido Correct (asegurado que funcione)
local sonido = Instance.new("Sound")
sonido.SoundId = "rbxassetid://9118823105" -- Correct
sonido.Volume = 1
sonido.Parent = boton

-- Botón minimizar
local minimizar = Instance.new("TextButton")
minimizar.Size = UDim2.new(0,40,0,40)
minimizar.Position = UDim2.new(1,-45,0,5)
minimizar.BackgroundColor3 = Color3.fromRGB(200,50,50)
minimizar.Text = "—"
minimizar.TextScaled = true
minimizar.ZIndex = 2
minimizar.Parent = cuadro

local minCorner = Instance.new("UICorner")
minCorner.CornerRadius = UDim.new(0,10)
minCorner.Parent = minimizar

-- Botón para reabrir GUI (oculto al inicio)
local abrirBtn = Instance.new("ImageButton")
abrirBtn.Size = UDim2.new(0,50,0,50)
abrirBtn.Position = UDim2.new(0.02,0,0.02,0)
abrirBtn.BackgroundColor3 = Color3.fromRGB(0,200,255)
abrirBtn.Visible = false
abrirBtn.ZIndex = 5
abrirBtn.Parent = gui

local abrirCorner = Instance.new("UICorner")
abrirCorner.CornerRadius = UDim.new(0,25)
abrirCorner.Parent = abrirBtn

-- Logo de Delta (puede ser cualquier imagen de Delta que tengas)
local logo = Instance.new("ImageLabel")
logo.Size = UDim2.new(0.8,0,0.8,0)
logo.Position = UDim2.new(0.1,0,0.1,0)
logo.BackgroundTransparency = 1
logo.Image = "rbxassetid://11777335250" -- Ejemplo logo Delta
logo.Parent = abrirBtn

-- Animación del botón Lag
local TweenService = game:GetService("TweenService")
local function animarBoton()
    local grow = TweenService:Create(boton, TweenInfo.new(0.1, Enum.EasingStyle.Quad, Enum.EasingDirection.Out), {Size = UDim2.new(0,220,0,55)})
    grow:Play()
    grow.Completed:Wait()
    boton.Size = UDim2.new(0,200,0,50)
end

local activado = false
local function activar()
    if activado then return end
    activado = true
    sonido:Play()
    animarBoton()

    boton.BackgroundColor3 = Color3.fromRGB(255,50,50)
    boton.Text = "Activado"

    for i = 10,1,-1 do
        texto.Text = "Listo ya puedes robar ("..i..")"
        task.wait(1)
    end

    boton.BackgroundColor3 = Color3.fromRGB(0,200,255)
    boton.Text = "Lag"
    texto.Text = ""
    activado = false
end

if boton.Activated then
    boton.Activated:Connect(activar)
else
    boton.MouseButton1Down:Connect(activar)
end

-- Minimizar GUI
minimizar.MouseButton1Click:Connect(function()
    cuadro.Visible = false
    abrirBtn.Visible = true
end)

-- Reabrir GUI
abrirBtn.MouseButton1Click:Connect(function()
    cuadro.Visible = true
    abrirBtn.Visible = false
end)
