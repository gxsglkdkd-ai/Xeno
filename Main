--[[
    XENO KEY GENERATOR v1.0
    Создание своих ключей для авторизации
]]

local Players = game:GetService("Players")
local HttpService = game:GetService("HttpService")
local TweenService = game:GetService("TweenService")

local lp = Players.LocalPlayer
local pg = lp:WaitForChild("PlayerGui")

-- Удаляем старые GUI
if pg:FindFirstChild("XenoKeyGen") then
    pg.XenoKeyGen:Destroy()
end

-- ========= GUI СОЗДАНИЕ =========
local ScreenGui = Instance.new("ScreenGui")
ScreenGui.Name = "XenoKeyGen"
ScreenGui.ResetOnSpawn = false
ScreenGui.Parent = pg

-- Blur эффект
local Blur = Instance.new("BlurEffect")
Blur.Size = 0
Blur.Parent = game:GetService("Lighting")
TweenService:Create(Blur, TweenInfo.new(0.5), {Size = 15}):Play()

-- Главное окно
local MainFrame = Instance.new("Frame")
MainFrame.Parent = ScreenGui
MainFrame.Size = UDim2.new(0, 500, 0, 450)
MainFrame.Position = UDim2.new(0.5, -250, 0.5, -225)
MainFrame.BackgroundColor3 = Color3.fromRGB(20, 20, 20)
MainFrame.BorderSizePixel = 0
MainFrame.Active = true
MainFrame.Draggable = true

local Corner = Instance.new("UICorner", MainFrame)
Corner.CornerRadius = UDim.new(0, 15)

-- Верхняя панель
local TopBar = Instance.new("Frame")
TopBar.Parent = MainFrame
TopBar.Size = UDim2.new(1, 0, 0, 60)
TopBar.BackgroundColor3 = Color3.fromRGB(0, 140, 255)
TopBar.BorderSizePixel = 0

local TopCorner = Instance.new("UICorner", TopBar)
TopCorner.CornerRadius = UDim.new(0, 15)

local Title = Instance.new("TextLabel")
Title.Parent = TopBar
Title.Text = "🔑 XENO KEY GENERATOR"
Title.Size = UDim2.new(1, 0, 1, 0)
Title.BackgroundTransparency = 1
Title.TextColor3 = Color3.fromRGB(255, 255, 255)
Title.Font = Enum.Font.GothamBlack
Title.TextSize = 24

-- Кнопка закрытия
local CloseBtn = Instance.new("TextButton")
CloseBtn.Parent = TopBar
CloseBtn.Text = "×"
CloseBtn.Size = UDim2.new(0, 45, 0, 45)
CloseBtn.Position = UDim2.new(1, -50, 0.5, -22.5)
CloseBtn.BackgroundColor3 = Color3.fromRGB(255, 60, 60)
CloseBtn.TextColor3 = Color3.fromRGB(255, 255, 255)
CloseBtn.Font = Enum.Font.GothamBold
CloseBtn.TextSize = 28
Instance.new("UICorner", CloseBtn).CornerRadius = UDim.new(1, 0)

CloseBtn.MouseButton1Click:Connect(function()
    TweenService:Create(Blur, TweenInfo.new(0.3), {Size = 0}):Play()
    ScreenGui:Destroy()
end)

-- Заголовок
local Header = Instance.new("TextLabel")
Header.Parent = MainFrame
Header.Text = "Создай свой ключ для авторизации"
Header.Size = UDim2.new(1, -30, 0, 35)
Header.Position = UDim2.new(0, 15, 0, 75)
Header.BackgroundTransparency = 1
Header.TextColor3 = Color3.fromRGB(255, 255, 255)
Header.Font = Enum.Font.GothamBold
Header.TextSize = 18
Header.TextXAlignment = Enum.TextXAlignment.Left

-- Поле для названия ключа
local KeyNameBox = Instance.new("TextBox")
KeyNameBox.Parent = MainFrame
KeyNameBox.PlaceholderText = "Название ключа (например: MY-KEY-2025)"
KeyNameBox.Size = UDim2.new(0.9, 0, 0, 45)
KeyNameBox.Position = UDim2.new(0.05, 0, 0, 120)
KeyNameBox.BackgroundColor3 = Color3.fromRGB(30, 30, 30)
KeyNameBox.TextColor3 = Color3.fromRGB(255, 255, 255)
KeyNameBox.Font = Enum.Font.Gotham
KeyNameBox.TextSize = 16
Instance.new("UICorner", KeyNameBox).CornerRadius = UDim.new(0, 10)

-- Поле длительности
local DurationBox = Instance.new("TextBox")
DurationBox.Parent = MainFrame
DurationBox.PlaceholderText = "Длительность в минутах (1440 = 1 день)"
DurationBox.Size = UDim2.new(0.9, 0, 0, 45)
DurationBox.Position = UDim2.new(0.05, 0, 0, 175)
DurationBox.BackgroundColor3 = Color3.fromRGB(30, 30, 30)
DurationBox.TextColor3 = Color3.fromRGB(255, 255, 255)
DurationBox.Font = Enum.Font.Gotham
DurationBox.TextSize = 16
Instance.new("UICorner", DurationBox).CornerRadius = UDim.new(0, 10)

-- Выбор роли (Dropdown)
local RoleFrame = Instance.new("Frame")
RoleFrame.Parent = MainFrame
RoleFrame.Size = UDim2.new(0.9, 0, 0, 45)
RoleFrame.Position = UDim2.new(0.05, 0, 0, 230)
RoleFrame.BackgroundColor3 = Color3.fromRGB(30, 30, 30)
Instance.new("UICorner", RoleFrame).CornerRadius = UDim.new(0, 10)

local RoleLabel = Instance.new("TextLabel")
RoleLabel.Parent = RoleFrame
RoleLabel.Size = UDim2.new(1, -120, 1, 0)
RoleLabel.Position = UDim2.new(0, 15, 0, 0)
RoleLabel.BackgroundTransparency = 1
RoleLabel.Text = "User"
RoleLabel.TextColor3 = Color3.fromRGB(255, 255, 255)
RoleLabel.Font = Enum.Font.Gotham
RoleLabel.TextSize = 16
RoleLabel.TextXAlignment = Enum.TextXAlignment.Left

local RoleBtn = Instance.new("TextButton")
RoleBtn.Parent = RoleFrame
RoleBtn.Text = "▼"
RoleBtn.Size = UDim2.new(0, 100, 1, 0)
RoleBtn.Position = UDim2.new(1, -115, 0, 0)
RoleBtn.BackgroundColor3 = Color3.fromRGB(50, 50, 50)
RoleBtn.TextColor3 = Color3.fromRGB(255, 255, 255)
RoleBtn.Font = Enum.Font.GothamBold
RoleBtn.TextSize = 16
Instance.new("UICorner", RoleBtn).CornerRadius = UDim.new(0, 10)

local currentRole = "User"
local dropdownOpen = false

-- Список ролей
local Dropdown = Instance.new("Frame")
Dropdown.Parent = MainFrame
Dropdown.Size = UDim2.new(0.9, 0, 0, 120)
Dropdown.Position = UDim2.new(0.05, 0, 0, 275)
Dropdown.BackgroundColor3 = Color3.fromRGB(40, 40, 40)
Dropdown.Visible = false
Instance.new("UICorner", Dropdown).CornerRadius = UDim.new(0, 10)

local RoleList = Instance.new("UIListLayout")
RoleList.Parent = Dropdown
RoleList.Padding = UDim.new(0, 2)

local roles = {"User", "Beta", "Owner"}
for i, role in ipairs(roles) do
    local roleOption = Instance.new("TextButton")
    roleOption.Size = UDim2.new(1, -10, 0, 35)
    roleOption.Position = UDim2.new(0, 5, 0, (i-1)*38)
    roleOption.BackgroundColor3 = Color3.fromRGB(50, 50, 50)
    roleOption.Text = role
    roleOption.TextColor3 = Color3.fromRGB(255, 255, 255)
    roleOption.Font = Enum.Font.Gotham
    roleOption.TextSize = 15
    roleOption.Parent = Dropdown
    Instance.new("UICorner", roleOption).CornerRadius = UDim.new(0, 8)
    
    roleOption.MouseButton1Click:Connect(function()
        currentRole = role
        RoleLabel.Text = role
        dropdownOpen = false
        Dropdown.Visible = false
    end)
end

RoleBtn.MouseButton1Click:Connect(function()
    dropdownOpen = not dropdownOpen
    Dropdown.Visible = dropdownOpen
end)

-- Кнопка генерации
local GenerateBtn = Instance.new("TextButton")
GenerateBtn.Parent = MainFrame
GenerateBtn.Text = "🎉 ГЕНЕРИРОВАТЬ КЛЮЧ"
GenerateBtn.Size = UDim2.new(0.9, 0, 0, 55)
GenerateBtn.Position = UDim2.new(0.05, 0, 0, 365)
GenerateBtn.BackgroundColor3 = Color3.fromRGB(0, 200, 100)
GenerateBtn.TextColor3 = Color3.fromRGB(255, 255, 255)
GenerateBtn.Font = Enum.Font.GothamBold
GenerateBtn.TextSize = 18
Instance.new("UICorner", GenerateBtn).CornerRadius = UDim.new(0, 12)

-- Статус и результат
local StatusLabel = Instance.new("TextLabel")
StatusLabel.Parent = MainFrame
StatusLabel.Size = UDim2.new(0.9, 0, 0, 30)
StatusLabel.Position = UDim2.new(0.05, 0, 0, 425)
StatusLabel.BackgroundTransparency = 1
StatusLabel.Text = "Готов к генерации"
StatusLabel.TextColor3 = Color3.fromRGB(150, 150, 150)
StatusLabel.Font = Enum.Font.GothamMedium
StatusLabel.TextSize = 14

local ResultLabel = Instance.new("TextLabel")
ResultLabel.Parent = MainFrame
ResultLabel.Size = UDim2.new(0.9, 0, 0, 25)
ResultLabel.Position = UDim2.new(0.05, 0, 0, 400)
ResultLabel.BackgroundTransparency = 1
ResultLabel.TextColor3 = Color3.fromRGB(0, 255, 100)
ResultLabel.Font = Enum.Font.GothamBold
ResultLabel.TextSize = 16
ResultLabel.TextXAlignment = Enum.TextXAlignment.Center

-- ========= ЛОГИКА ГЕНЕРАЦИИ =========
local function UpdateStatus(text, color)
    StatusLabel.Text = text
    StatusLabel.TextColor3 = color
end

local function GenerateRandomKey(prefix)
    local chars = "ABCDEFGHIJKLMNOPQRSTUVWXYZ0123456789"
    local key = prefix or ""
    for i = 1, 12 do
        key = key .. chars:sub(math.random(1, #chars), 1)
    end
    return key
end

GenerateBtn.MouseButton1Click:Connect(function()
    local keyName = KeyNameBox.Text:gsub("^%s*(.-)%s*$", "%1")
    local durationText = DurationBox.Text:gsub("^%s*(.-)%s*$", "%1")
    
    -- Проверки
    if keyName == "" then
        UpdateStatus("❌ Введите название ключа!", Color3.fromRGB(255, 100, 100))
        return
    end
    
    local duration = tonumber(durationText)
    if not duration or duration <= 0 then
        UpdateStatus("❌ Введите корректную длительность!", Color3.fromRGB(255, 100, 100))
        return
    end
    
    -- Генерируем ключ
    local newKey = GenerateRandomKey(keyName:upper():gsub("%s+", "-"))
    
    -- Загружаем базу ключей
    local KeyDatabase = {}
    local dbFile = "XenoAuth_Keys.json"
    
    if isfile and isfile(dbFile) and readfile then
        local success, decoded = pcall(function()
            return HttpService:JSONDecode(readfile(dbFile))
        end)
        if success and decoded then
            KeyDatabase = decoded
        end
    end
    
    -- Добавляем новый ключ
    KeyDatabase[newKey] = {
        Status = "Usred",           -- Готов к активации
        Duration = duration,        -- В минутах
        HWID = nil,
        SubscriptionEnd = nil,
        Role = currentRole          -- User/Beta/Owner
    }
    
    -- Сохраняем
    if writefile then
        writefile(dbFile, HttpService:JSONEncode(KeyDatabase, true))
    end
    
    -- Показываем результат
    ResultLabel.Text = "✅ " .. newKey
    UpdateStatus("Ключ успешно создан и добавлен в базу!", Color3.fromRGB(0, 255, 100))
    
    print("━━━━━━━━━━━━━━━━━━━━")
    print("🎉 НОВЫЙ КЛЮЧ СОЗДАН!")
    print("🔑 Ключ: " .. newKey)
    print("⏰ Длительность: " .. duration .. " минут")
    print("👤 Роль: " .. currentRole)
    print("━━━━━━━━━━━━━━━━━━━━")
    
    -- Очищаем поля
    KeyNameBox.Text = ""
    DurationBox.Text = ""
end)

-- Hover эффекты
local function AddHover(button, hoverColor, normalColor)
    button.MouseEnter:Connect(function()
        TweenService:Create(button, TweenInfo.new(0.2), {BackgroundColor3 = hoverColor}):Play()
    end)
    button.MouseLeave:Connect(function()
        TweenService:Create(button, TweenInfo.new(0.2), {BackgroundColor3 = normalColor}):Play()
    end)
end

AddHover(GenerateBtn, Color3.fromRGB(0, 220, 120), Color3.fromRGB(0, 200, 100))
AddHover(RoleBtn, Color3.fromRGB(70, 70, 70), Color3.fromRGB(50, 50, 50))
AddHover(CloseBtn, Color3.fromRGB(255, 80, 80), Color3.fromRGB(255, 60, 60))

-- Анимация появления
MainFrame.Size = UDim2.new(0, 0, 0, 0)
TweenService:Create(MainFrame, TweenInfo.new(0.6, Enum.EasingStyle.Back), {
    Size = UDim2.new(0, 500, 0, 450)
}):Play()

print("✅ Xeno Key Generator запущен!")
print("📝 Введите название, длительность и выберите роль → ГЕНЕРИРОВАТЬ")
