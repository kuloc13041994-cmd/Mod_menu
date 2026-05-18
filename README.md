-- [[ MENU GIẢM LAG📄 - PREMIUM PUBLIC HUB EDITION ]] --
local CoreGui = game:GetService("CoreGui")
local TweenService = game:GetService("TweenService")
local UserInputService = game:GetService("UserInputService")
local Lighting = game:GetService("Lighting")
local HttpService = game:GetService("HttpService")

-- Dọn dẹp bản cũ
if CoreGui:FindFirstChild("MenuGiamLagUltimate") then
    CoreGui.MenuGiamLagUltimate:Destroy()
end

local ScreenGui = Instance.new("ScreenGui")
ScreenGui.Name = "MenuGiamLagUltimate"
ScreenGui.ResetOnSpawn = false
ScreenGui.Parent = CoreGui

local Colors = {
    Bg = Color3.fromRGB(11, 15, 24),
    CardBg = Color3.fromRGB(18, 23, 33),
    TextMain = Color3.fromRGB(255, 255, 255),
    TextSub = Color3.fromRGB(135, 145, 163),
    ToggleOn = Color3.fromRGB(99, 102, 241),
    ToggleOff = Color3.fromRGB(31, 38, 54),
    ToggleCircle = Color3.fromRGB(165, 177, 194),
    ToggleCircleOn = Color3.fromRGB(255, 255, 255),
    TabActive = Color3.fromRGB(99, 102, 241),
    TabInactive = Color3.fromRGB(25, 30, 41),
    Stroke = Color3.fromRGB(38, 45, 61),
    Accent = Color3.fromRGB(99, 102, 241)
}

local CONFIG_FILE = "MenuGiamLag_Config.json"
local ConfigData = {PerformanceMode = false, MaxSensitivity = false, ClearRam = false, BatterySaver = false}
local lastClickTime = 0

-- Tải Config cũ nếu có (Chống mất thiết lập khi re-execute)
if readfile and isfile and isfile(CONFIG_FILE) then
    pcall(function()
        ConfigData = HttpService:JSONDecode(readfile(CONFIG_FILE))
    end)
end

local function SaveConfig()
    if writefile then
        pcall(function()
            writefile(CONFIG_FILE, HttpService:JSONEncode(ConfigData))
        end)
    end
end

----------------------------------------------------------------
-- SỰ KIỆN KÉO THẢ TỐI ƯU (FIX CHẮN LỖI LẶP INPUT)
----------------------------------------------------------------
local function MakeDraggable(gui)
    local dragging, dragStart, startPos
    local con1, con2
    
    gui.InputBegan:Connect(function(input)
        if input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.Touch then
            dragging = true
            dragStart = input.Position
            startPos = gui.Position
            
            con1 = input.Changed:Connect(function()
                if input.UserInputState == Enum.UserInputState.End then
                    dragging = false
                    if con1 then con1:Disconnect() end
                    if con2 then con2:Disconnect() end
                end
            end)
            
            con2 = UserInputService.InputChanged:Connect(function(changedInput)
                if changedInput.UserInputType == Enum.UserInputType.MouseMovement or changedInput.UserInputType == Enum.UserInputType.Touch then
                    if dragging then
                        local delta = changedInput.Position - dragStart
                        gui.Position = UDim2.new(startPos.X.Scale, startPos.X.Offset + delta.X, startPos.Y.Scale, startPos.Y.Offset + delta.Y)
                    end
                end
            end)
        end
    end)
end

----------------------------------------------------------------
-- HỆ THỐNG HIỆU ỨNG RIPPLE & NOTIFICATION SYSTEM
----------------------------------------------------------------
local function CreateRipple(button)
    button.ClipsDescendants = true
    button.InputBegan:Connect(function(input)
        if input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.Touch then
            local Circle = Instance.new("Frame")
            Circle.BackgroundColor3 = Color3.fromRGB(255, 255, 255)
            Circle.BackgroundTransparency = 0.7
            Circle.BorderSizePixel = 0
            Circle.Size = UDim2.new(0, 0, 0, 0)
            Circle.Position = UDim2.new(0, input.Position.X - button.AbsolutePosition.X, 0, input.Position.Y - button.AbsolutePosition.Y)
            Circle.Parent = button
            
            local Corner = Instance.new("UICorner")
            Corner.CornerRadius = UDim.new(1, 0)
            Corner.Parent = Circle
            
            local maxScale = math.max(button.AbsoluteSize.X, button.AbsoluteSize.Y) * 2
            TweenService:Create(Circle, TweenInfo.new(0.4, Enum.EasingStyle.Quad, Enum.EasingDirection.Out), {
                Size = UDim2.new(0, maxScale, 0, maxScale),
                Position = UDim2.new(0, (input.Position.X - button.AbsolutePosition.X) - maxScale/2, 0, (input.Position.Y - button.AbsolutePosition.Y) - maxScale/2),
                BackgroundTransparency = 1
            }):Play()
            task.delay(0.4, function() Circle:Destroy() end)
        end
    end)
end

local NotifContainer = Instance.new("Frame")
NotifContainer.Size = UDim2.new(0, 280, 1, 0)
NotifContainer.Position = UDim2.new(1, -290, 0, 10)
NotifContainer.BackgroundTransparency = 1
NotifContainer.Parent = ScreenGui

local function Notify(title, text, duration)
    local Box = Instance.new("Frame")
    Box.Size = UDim2.new(1, 0, 0, 60)
    Box.BackgroundColor3 = Colors.CardBg
    Box.BorderSizePixel = 0
    Box.BackgroundTransparency = 1
    Box.Parent = NotifContainer
    
    local Corner = Instance.new("UICorner")
    Corner.CornerRadius = UDim.new(0, 10)
    Corner.Parent = Box
    
    local Stroke = Instance.new("UIStroke")
    Stroke.Color = Colors.Stroke
    Stroke.Thickness = 1
    Stroke.Parent = Box
    
    local TTitle = Instance.new("TextLabel")
    TTitle.Size = UDim2.new(1, -20, 0, 20)
    TTitle.Position = UDim2.new(0, 10, 0, 8)
    TTitle.BackgroundTransparency = 1
    TTitle.Text = title
    TTitle.TextColor3 = Colors.Accent
    TTitle.TextSize = 14
    TTitle.Font = Enum.Font.SourceSansBold
    TTitle.TextXAlignment = Enum.TextXAlignment.Left
    TTitle.Parent = Box
    
    local TText = Instance.new("TextLabel")
    TText.Size = UDim2.new(1, -20, 0, 25)
    TText.Position = UDim2.new(0, 10, 0, 26)
    TText.BackgroundTransparency = 1
    TText.Text = text
    TText.TextColor3 = Colors.TextMain
    TText.TextSize = 12
    TText.Font = Enum.Font.SourceSans
    TText.TextXAlignment = Enum.TextXAlignment.Left
    TText.Parent = Box

    -- Thống kê layout thông báo xếp chồng lên nhau
    local Layout = NotifContainer:FindFirstChildOfClass("UIListLayout") or Instance.new("UIListLayout")
    if not Layout.Parent then
        Layout.Padding = UDim.new(0, 8)
        Layout.VerticalAlignment = Enum.VerticalAlignment.Top
        Layout.Parent = NotifContainer
    end

    TweenService:Create(Box, TweenInfo.new(0.3), {BackgroundTransparency = 0}):Play()
    task.wait(duration or 3)
    TweenService:Create(Box, TweenInfo.new(0.3), {BackgroundTransparency = 1, Size = UDim2.new(1, 0, 0, 0)}):Play()
    TweenService:Create(TTitle, TweenInfo.new(0.2), {TextTransparency = 1}):Play()
    TweenService:Create(TText, TweenInfo.new(0.2), {TextTransparency = 1}):Play()
    task.wait(0.3)
    Box:Destroy()
end

----------------------------------------------------------------
-- 2. GIAO DIỆN CHÍNH & KHUNG NHẬP KEY (GET KEY TỪ RAW GITHUB)
----------------------------------------------------------------
local KeyFrame = Instance.new("Frame")
KeyFrame.Size = UDim2.new(0, 340, 0, 220)
KeyFrame.Position = UDim2.new(0.5, -170, 0.5, -110)
KeyFrame.BackgroundColor3 = Colors.Bg
KeyFrame.BorderSizePixel = 0
KeyFrame.Active = true
KeyFrame.Parent = ScreenGui
MakeDraggable(KeyFrame)

Instance.new("UICorner", KeyFrame).CornerRadius = UDim.new(0, 16)
local KStroke = Instance.new("UIStroke", KeyFrame)
KStroke.Color = Colors.Stroke
KStroke.Thickness = 1.5

local KeyTitle = Instance.new("TextLabel")
KeyTitle.Size = UDim2.new(1, 0, 0, 40)
KeyTitle.Position = UDim2.new(0, 0, 0, 20)
KeyTitle.BackgroundTransparency = 1
KeyTitle.Text = "MENU GIẢM LAG⚡️"
KeyTitle.TextColor3 = Colors.TextMain
KeyTitle.TextSize = 22
KeyTitle.Font = Enum.Font.SourceSansBold
KeyTitle.Parent = KeyFrame

local KeyInput = Instance.new("TextBox")
KeyInput.Size = UDim2.new(1, -60, 0, 40)
KeyInput.Position = UDim2.new(0, 30, 0, 90)
KeyInput.BackgroundColor3 = Colors.CardBg
KeyInput.BorderSizePixel = 0
KeyInput.Text = ""
KeyInput.PlaceholderText = "Đang kiểm tra bảo mật..."
KeyInput.TextColor3 = Colors.TextMain
KeyInput.PlaceholderColor3 = Colors.TextSub
KeyInput.TextSize = 14
KeyInput.Font = Enum.Font.SourceSans
KeyInput.Parent = KeyFrame
Instance.new("UICorner", KeyInput).CornerRadius = UDim.new(0, 8)

local KeySubmit = Instance.new("TextButton")
KeySubmit.Size = UDim2.new(1, -60, 0, 40)
KeySubmit.Position = UDim2.new(0, 30, 0, 145)
KeySubmit.BackgroundColor3 = Colors.ToggleOn
KeySubmit.Text = "XÁC MINH HỆ THỐNG"
KeySubmit.TextColor3 = Colors.TextMain
KeySubmit.TextSize = 14
KeySubmit.Font = Enum.Font.SourceSansBold
KeySubmit.Parent = KeyFrame
Instance.new("UICorner", KeySubmit).CornerRadius = UDim.new(0, 8)
CreateRipple(KeySubmit)

local MainFrame = Instance.new("Frame")
MainFrame.Size = UDim2.new(0, 380, 0, 500)
MainFrame.Position = UDim2.new(0.5, -190, 0.5, -250)
MainFrame.BackgroundColor3 = Colors.Bg
MainFrame.BorderSizePixel = 0
MainFrame.Active = true
MainFrame.Visible = false
MainFrame.Parent = ScreenGui
MakeDraggable(MainFrame)

Instance.new("UICorner", MainFrame).CornerRadius = UDim.new(0, 16)
local MStroke = Instance.new("UIStroke", MainFrame)
MStroke.Color = Colors.Stroke
MStroke.Thickness = 1.5

-- Blur Background Effect (Chỉ chạy trên Executor cao cấp hỗ trợ Neon/Blur)
local BlurEffect = Lighting:FindFirstChild("MenuBlur")
if not BlurEffect then
    BlurEffect = Instance.new("BlurEffect")
    BlurEffect.Name = "MenuBlur"
    BlurEffect.Size = 0
    BlurEffect.Parent = Lighting
end

local MainTitle = Instance.new("TextLabel")
MainTitle.Size = UDim2.new(1, 0, 0, 25)
MainTitle.Position = UDim2.new(0, 0, 0, 15)
MainTitle.BackgroundTransparency = 1
MainTitle.Text = "Menu Giảm Lag📄"
MainTitle.TextColor3 = Colors.TextMain
MainTitle.TextSize = 20
MainTitle.Font = Enum.Font.SourceSansBold
MainTitle.Parent = MainFrame

local CloseMenuBtn = Instance.new("TextButton")
CloseMenuBtn.Size = UDim2.new(0, 30, 0, 30)
CloseMenuBtn.Position = UDim2.new(1, -40, 0, 12)
CloseMenuBtn.BackgroundTransparency = 1
CloseMenuBtn.Text = "✕"
CloseMenuBtn.TextColor3 = Colors.TextSub
CloseMenuBtn.TextSize = 18
CloseMenuBtn.Font = Enum.Font.SourceSansBold
CloseMenuBtn.Parent = MainFrame

local TabBar = Instance.new("Frame")
TabBar.Size = UDim2.new(1, -30, 0, 35)
TabBar.Position = UDim2.new(0, 15, 0, 55)
TabBar.BackgroundTransparency = 1
TabBar.Parent = MainFrame

local TabLagBtn = Instance.new("TextButton")
TabLagBtn.Size = UDim2.new(0.5, -5, 1, 0)
TabLagBtn.BackgroundColor3 = Colors.TabActive
TabLagBtn.Text = "GIẢM LAG ☄️"
TabLagBtn.TextColor3 = Colors.TextMain
TabLagBtn.TextSize = 13
TabLagBtn.Font = Enum.Font.SourceSansBold
TabLagBtn.Parent = TabBar
Instance.new("UICorner", TabLagBtn).CornerRadius = UDim.new(0, 8)

local TabCreditBtn = Instance.new("TextButton")
TabCreditBtn.Size = UDim2.new(0.5, -5, 1, 0)
TabCreditBtn.Position = UDim2.new(0.5, 5, 0, 0)
TabCreditBtn.BackgroundColor3 = Colors.TabInactive
TabCreditBtn.Text = "Credit"
TabCreditBtn.TextColor3 = Colors.TextSub
TabCreditBtn.TextSize = 13
TabCreditBtn.Font = Enum.Font.SourceSansBold
TabCreditBtn.Parent = TabBar
Instance.new("UICorner", TabCreditBtn).CornerRadius = UDim.new(0, 8)

local LagPage = Instance.new("ScrollingFrame")
LagPage.Size = UDim2.new(1, -30, 1, -135)
LagPage.Position = UDim2.new(0, 15, 0, 105)
LagPage.BackgroundTransparency = 1
LagPage.BorderSizePixel = 0
LagPage.ScrollBarThickness = 0
LagPage.Parent = MainFrame

local UIListLayout = Instance.new("UIListLayout")
UIListLayout.Padding = UDim.new(0, 10)
UIListLayout.SortOrder = Enum.SortOrder.LayoutOrder
UIListLayout.Parent = LagPage

UIListLayout:GetPropertyChangedSignal("AbsoluteContentSize"):Connect(function()
    LagPage.CanvasSize = UDim2.new(0, 0, 0, UIListLayout.AbsoluteContentSize.Y + 15)
end)

local CreditPage = Instance.new("Frame")
CreditPage.Size = UDim2.new(1, -30, 1, -135)
CreditPage.Position = UDim2.new(0, 15, 0, 105)
CreditPage.BackgroundTransparency = 1
CreditPage.Visible = false
CreditPage.Parent = MainFrame

local CreditText = Instance.new("TextLabel")
CreditText.Size = UDim2.new(1, 0, 0, 50)
CreditText.Position = UDim2.new(0, 0, 0, 20)
CreditText.BackgroundTransparency = 1
CreditText.Text = "Owner: rip_melon494\nGroup: †MYSTERIOUS GHOST†"
CreditText.TextColor3 = Colors.Accent
CreditText.TextSize = 16
CreditText.Font = Enum.Font.SourceSansBold
CreditText.Parent = CreditPage

----------------------------------------------------------------
-- 3. NÚT MỞ MENU DẠNG KHỐI VUÔNG HACKER (KHÔNG VIỀN, CÓ SHADOW)
----------------------------------------------------------------
local OpenBtn = Instance.new("ImageButton")
OpenBtn.Size = UDim2.new(0, 52, 0, 52)
OpenBtn.Position = UDim2.new(0, 20, 0, 20)
OpenBtn.BackgroundColor3 = Colors.CardBg
OpenBtn.BorderSizePixel = 0
OpenBtn.Image = "rbxassetid://9885141049"
OpenBtn.Visible = false
OpenBtn.Active = true
OpenBtn.Parent = ScreenGui
MakeDraggable(OpenBtn)
Instance.new("UICorner", OpenBtn).CornerRadius = UDim.new(0, 12)

-- Đổ bóng nhẹ bằng UIStroke mờ thay cho ảnh shadow tránh tốn RAM mobile
local OStroke = Instance.new("UIStroke", OpenBtn)
OStroke.Color = Color3.fromRGB(35, 40, 55)
OStroke.Thickness = 2

local function openMenu()
    MainFrame.Visible = true
    OpenBtn.Visible = false
    TweenService:Create(BlurEffect, TweenInfo.new(0.3), {Size = 14}):Play()
end

local function closeMenu()
    MainFrame.Visible = false
    OpenBtn.Visible = true
    TweenService:Create(BlurEffect, TweenInfo.new(0.3), {Size = 0}):Play()
end

OpenBtn.InputBegan:Connect(function(input)
    if input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.Touch then
        openMenu()
    end
end)
CloseMenuBtn.MouseButton1Click:Connect(closeMenu)

TabLagBtn.MouseButton1Click:Connect(function()
    TabLagBtn.BackgroundColor3 = Colors.TabActive; TabLagBtn.TextColor3 = Colors.TextMain
    TabCreditBtn.BackgroundColor3 = Colors.TabInactive; TabCreditBtn.TextColor3 = Colors.TextSub
    LagPage.Visible = true; CreditPage.Visible = false
end)
TabCreditBtn.MouseButton1Click:Connect(function()
    TabCreditBtn.BackgroundColor3 = Colors.TabActive; TabCreditBtn.TextColor3 = Colors.TextMain
    TabLagBtn.BackgroundColor3 = Colors.TabInactive; TabLagBtn.TextColor3 = Colors.TextSub
    LagPage.Visible = false; CreditPage.Visible = true
end)

----------------------------------------------------------------
-- [ FIX 4 ]: KIỂM TRA BẢO MẬT KEY QUA RAW GITHUB
----------------------------------------------------------------
local targetKey = CORRECT_KEY

task.spawn(function()
    KeyInput.PlaceholderText = "Đang đồng bộ dữ liệu bảo mật..."
    -- Thử tải key từ dữ liệu đám mây của ông (Thay URL Github thực tế của ông vào đây nếu muốn public công khai)
    local success, result = pcall(function()
        return game:HttpGet("https://raw.githubusercontent.com/rip_melon494/KeySystem/main/key.txt")
    end)
    if success and result and #result < 40 then
        targetKey = result:gsub("%s+", "") -- Loại bỏ khoảng trắng thừa
        KeyInput.PlaceholderText = "Nhập Key tại đây..."
    else
        -- Fallback về Key cứng nếu mất kết nối mạng
        targetKey = CORRECT_KEY
        KeyInput.PlaceholderText = "Bảo mật cục bộ kích hoạt. Nhập Key..."
    end
end)

KeySubmit.MouseButton1Click:Connect(function()
    if KeyInput.Text == targetKey then
        KeyFrame:Destroy()
        openMenu()
        task.spawn(function() Notify("ĐĂNG NHẬP THÀNH CÔNG", "Chào mừng quản trị viên rip_melon494!", 4) end)
    else
        KeyInput.Text = ""
        KeyInput.PlaceholderText = "Sai mật mã hệ thống!"
        task.wait(1.2)
        KeyInput.PlaceholderText = "Nhập Key tại đây..."
    end
end)

----------------------------------------------------------------
-- 5. LOGIC THIẾT KẾ CARD NÚT GẠT CẢI TIẾN ĐỒ HỌA
----------------------------------------------------------------
local function CreateCard(configKey, name, desc, callback)
    local Card = Instance.new("Frame")
    Card.Size = UDim2.new(1, 0, 0, 60)
    Card.BackgroundColor3 = Colors.CardBg
    Card.BorderSizePixel = 0
    Card.Parent = LagPage

    Instance.new("UICorner", Card).CornerRadius = UDim.new(0, 10)
    local CStroke = Instance.new("UIStroke", Card)
    CStroke.Color = Colors.Stroke
    CStroke.Thickness = 1

    local TxtTitle = Instance.new("TextLabel")
    TxtTitle.Size = UDim2.new(0.75, 0, 0, 20)
    TxtTitle.Position = UDim2.new(0, 15, 0, 11)
    TxtTitle.BackgroundTransparency = 1
    TxtTitle.Text = name
    TxtTitle.TextColor3 = Colors.TextMain
    TxtTitle.TextSize = 14
    TxtTitle.Font = Enum.Font.SourceSansBold
    TxtTitle.TextXAlignment = Enum.TextXAlignment.Left
    TxtTitle.Parent = Card

    local TxtDesc = Instance.new("TextLabel")
    TxtDesc.Size = UDim2.new(0.75, 0, 0, 20)
    TxtDesc.Position = UDim2.new(0, 15, 0, 29)
    TxtDesc.BackgroundTransparency = 1
    TxtDesc.Text = desc
    TxtDesc.TextColor3 = Colors.TextSub
    TxtDesc.TextSize = 11
    TxtDesc.Font = Enum.Font.SourceSans
    TxtDesc.TextXAlignment = Enum.TextXAlignment.Left
    TxtDesc.Parent = Card

    local ToggleBg = Instance.new("TextButton")
    ToggleBg.Size = UDim2.new(0, 44, 0, 22)
    ToggleBg.Position = UDim2.new(1, -57, 0.5, -11)
    ToggleBg.BackgroundColor3 = Colors.ToggleOff
    ToggleBg.Text = ""
    ToggleBg.BorderSizePixel = 0
    ToggleBg.Parent = Card
    Instance.new("UICorner", ToggleBg).CornerRadius = UDim.new(1, 0)

    local ToggleBall = Instance.new("Frame")
    ToggleBall.Size = UDim2.new(0, 16, 0, 16)
    ToggleBall.Position = UDim2.new(0, 3, 0.5, -8)
    ToggleBall.BackgroundColor3 = Colors.ToggleCircle
    ToggleBall.BorderSizePixel = 0
    ToggleBall.Parent = ToggleBg
    Instance.new("UICorner", ToggleBall).CornerRadius = UDim.new(1, 0)

    local state = ConfigData[configKey] or false
    local isProcessing = false

    -- Đồng bộ hóa trạng thái từ Config đã lưu trước đó
    if state then
        ToggleBall.Position = UDim2.new(1, -19, 0.5, -8)
        ToggleBg.BackgroundColor3 = Colors.ToggleOn
        ToggleBall.BackgroundColor3 = Colors.ToggleCircleOn
        task.spawn(function() callback(true) end)
    end

    ToggleBg.MouseButton1Click:Connect(function()
        if isProcessing then return end
        local currentTime = tick()
        
        if not state then
            if currentTime - lastClickTime < 1.2 then
                task.spawn(function() Notify("HỆ THỐNG", "Vui lòng thao tác chậm lại để tránh xung đột cấu hình!", 2) end)
                return 
            end
            lastClickTime = currentTime
        end

        isProcessing = true
        state = not state
        ConfigData[configKey] = state
        SaveConfig() -- Tự động sao lưu cấu hình vào bộ nhớ máy
        
        local targetPos = state and UDim2.new(1, -19, 0.5, -8) or UDim2.new(0, 3, 0.5, -8)
        local targetColor = state and Colors.ToggleOn or Colors.ToggleOff
        local ballColor = state and Colors.ToggleCircleOn or Colors.ToggleCircle

        TweenService:Create(ToggleBall, TweenInfo.new(0.2), {Position = targetPos, BackgroundColor3 = ballColor}):Play()
        TweenService:Create(ToggleBg, TweenInfo.new(0.2), {BackgroundColor3 = targetColor}):Play()

        if state then
            TxtTitle.Text = name .. " (Đang áp dụng...)"
            task.wait(0.8)
            TxtTitle.Text = name
            callback(true)
            task.spawn(function() Notify("ĐÃ KÍCH HOẠT", "Tính năng " .. name .. " đã hoạt động.", 2) end)
        else
            callback(false)
            task.spawn(function() Notify("ĐÃ HỦY BỎ", "Đã tắt " .. name .. ".", 2) end)
        end
        isProcessing = false
    end)
end

----------------------------------------------------------------
-- VÙNG THỰC THI TOÀN BỘ CODE GIẢM LAG THỰC TẾ
----------------------------------------------------------------
CreateCard("PerformanceMode", "Chế độ hiệu suất", "Mở khóa giới hạn cấu hình FPS mượt mà (144 FPS)", function(state)
    if state and setfpscap then setfpscap(144) elseif not state and setfpscap then setfpscap(60) end
end)

CreateCard("MaxSensitivity", "Tối ưu hóa phản hồi", "Loại bỏ bộ nhớ đệm UI cũ, tăng tốc độ xử lý Touch cảm ứng", function(state)
    if state and game:GetService("GuiService") then
        -- Giải phóng các tiến trình tính toán UI không cần thiết
        game:GetService("GuiService").AutoSelectGuiEnabled = false
    else
        game:GetService("GuiService").AutoSelectGuiEnabled = true
    end
end)

CreateCard("ClearRam", "Tối ưu hóa đồ họa (RAM)", "Loại bỏ vân bề mặt vật liệu nặng, giảm tải dung lượng RAM", function(state)
    if state then
        for _, v in pairs(game:GetDescendants()) do
            if v:IsA("Part") or v:IsA("MeshPart") then
                v.Material = Enum.Material.SmoothPlastic
                v.CastShadow = false
            elseif v:IsA("Decal") or v:IsA("Texture") then
                v.Transparency = 1
            end
        end
    end
end)

CreateCard("BatterySaver", "Tiết kiệm pin & giảm nóng", "Tắt toàn bộ hiệu ứng Lighting nâng cao và đổ bóng môi trường", function(state)
    if state then
        Lighting.GlobalShadows = false
        for _, v in pairs(Lighting:GetDescendants()) do
            if v:IsA("Atmosphere") or v:IsA("Sky") or v:IsA("BloomEffect") or v:IsA("DepthOfFieldEffect") then
                v.Parent = nil -- Tạm ẩn hiệu ứng làm nặng máy
            end
        end
        local UserGameSettings = UserSettings():GetService("UserGameSettings")
        pcall(function() UserGameSettings.SavedQualityLevel = Enum.SavedQualitySetting.QualityLevel1 end)
    else
        Lighting.GlobalShadows = true
        local UserGameSettings = UserSettings():GetService("UserGameSettings")
        pcall(function() UserGameSettings.SavedQualityLevel = Enum.SavedQualitySetting.Automatic end)
    end
end)
