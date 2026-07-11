-- [[ CONTROL V18 - MOBILE LIGHT REAL GRAPHICS ]]
-- 부방장님 요청 반영: 델타 모바일 버전 최적화 렉 방지 및 경량화 그래픽 엔진 탑재! 📱❄️☀️

local Players = game:GetService("Players")
local lp = Players.LocalPlayer
local camera = workspace.CurrentCamera
local RunService = game:GetService("RunService")
local Lighting = game:GetService("Lighting")
local UserInputService = game:GetService("UserInputService")
local Stats = game:GetService("Stats")

-- [ CONTROL V18 세팅 ]
local AimSettings = { Enabled = false, FOV_Radius = 150, TargetPart = "Head" }
local BaseSettings = { Fly = false, FlySpeed = 50, Esp = false, Noclip = false, InfJump = false }
local ShaderSettings = { Enabled = true, SnowEnabled = true, RTXEnabled = true }
local BrightSettings = { Enabled = false }

local moveUp, moveDown = false, false
local flyVelocity, flyGyro = nil, nil
local originalAmbient, originalOutdoor = Lighting.Ambient, Lighting.OutdoorAmbient

-- 모바일 기본 프레임 리미트 해제
if setfpscap then setfpscap(120) end

-- FOV 원 생성
local FOVCircle = Drawing.new("Circle")
FOVCircle.Thickness = 1.2
FOVCircle.Filled = false
FOVCircle.Color = Color3.fromRGB(140, 110, 255)
FOVCircle.Visible = false

-- ====================================================================
-- 📱 [ UI 강제 출력 - CORE-GUI 절대 경로 주입 ]
-- ====================================================================
local ScreenGui = Instance.new("ScreenGui")
ScreenGui.Name = "ControlV18MobileEdition"
ScreenGui.ResetOnSpawn = false

local TargetGui = game:GetService("CoreGui")
if not TargetGui then TargetGui = lp:WaitForChild("PlayerGui", 5) end
ScreenGui.Parent = TargetGui

-- [ 모바일 실시간 FPS / PING 모니터링 보드 ]
local InfoBoard = Instance.new("Frame", ScreenGui)
InfoBoard.Size = UDim2.new(0, 120, 0, 40)
InfoBoard.Position = UDim2.new(1, -135, 0, 15)
InfoBoard.BackgroundColor3 = Color3.fromRGB(13, 15, 24)
InfoBoard.BackgroundTransparency = 0.3
InfoBoard.BorderSizePixel = 0
local UICornerBoard = Instance.new("UICorner", InfoBoard) UICornerBoard.CornerRadius = UDim.new(0, 6)

local FpsLabel = Instance.new("TextLabel", InfoBoard)
FpsLabel.Size = UDim2.new(1, -10, 0, 18) FpsLabel.Position = UDim2.new(0, 8, 0, 2)
FpsLabel.Text = "FPS: Calculating..." FpsLabel.TextColor3 = Color3.fromRGB(0, 255, 150)
FpsLabel.Font = Enum.Font.Code FpsLabel.TextSize = 10 FpsLabel.TextXAlignment = Enum.TextXAlignment.Left FpsLabel.BackgroundTransparency = 1

local PingLabel = Instance.new("TextLabel", InfoBoard)
PingLabel.Size = UDim2.new(1, -10, 0, 18) PingLabel.Position = UDim2.new(0, 8, 0, 18)
PingLabel.Text = "PING: Calculating..." PingLabel.TextColor3 = Color3.fromRGB(255, 180, 0)
PingLabel.Font = Enum.Font.Code PingLabel.TextSize = 10 PingLabel.TextXAlignment = Enum.TextXAlignment.Left PingLabel.BackgroundTransparency = 1

-- 메인 프레임 (모바일 터치 조작 최적화 크기)
local MainFrame = Instance.new("Frame", ScreenGui)
MainFrame.Size = UDim2.new(0, 430, 0, 310) 
MainFrame.Position = UDim2.new(0.5, -215, 0.4, -155) 
MainFrame.BackgroundColor3 = Color3.fromRGB(13, 15, 24)
MainFrame.BorderSizePixel = 0
MainFrame.Active = true MainFrame.Draggable = true
local UICorner1 = Instance.new("UICorner", MainFrame) UICorner1.CornerRadius = UDim.new(0, 10)

-- 상단 바
local TopBar = Instance.new("Frame", MainFrame)
TopBar.Size = UDim2.new(1, 0, 0, 38) TopBar.BackgroundColor3 = Color3.fromRGB(20, 23, 38)
local UICorner2 = Instance.new("UICorner", TopBar) UICorner2.CornerRadius = UDim.new(0, 10)

local Title = Instance.new("TextLabel", TopBar)
Title.Size = UDim2.new(1, -60, 1, 0) Title.Position = UDim2.new(0, 15, 0, 0)
Title.Text = "🔮 CONTROL V18 - MOBILE FIX"
Title.TextColor3 = Color3.fromRGB(255, 255, 255) Title.TextXAlignment = Enum.TextXAlignment.Left
Title.Font = Enum.Font.GothamBold Title.TextSize = 12 Title.BackgroundTransparency = 1

local MinimizeBtn = Instance.new("TextButton", TopBar)
MinimizeBtn.Size = UDim2.new(0, 24, 0, 24) MinimizeBtn.Position = UDim2.new(1, -34, 0, 7)
MinimizeBtn.BackgroundColor3 = Color3.fromRGB(30, 35, 54) MinimizeBtn.Text = "✕"
MinimizeBtn.TextColor3 = Color3.fromRGB(180, 190, 220) MinimizeBtn.BorderSizePixel = 0
local UICornerMin = Instance.new("UICorner", MinimizeBtn) UICornerMin.CornerRadius = UDim.new(0, 6)

-- 좌측 탭 전환 패널
local TabFrame = Instance.new("Frame", MainFrame)
TabFrame.Size = UDim2.new(0, 115, 1, -38) TabFrame.Position = UDim2.new(0, 0, 0, 38)
TabFrame.BackgroundColor3 = Color3.fromRGB(16, 18, 30) TabFrame.BorderSizePixel = 0

-- 콘텐츠 프레임
local BaseContent = Instance.new("Frame", MainFrame)
BaseContent.Size = UDim2.new(1, -125, 1, -48) BaseContent.Position = UDim2.new(0, 120, 0, 43)
BaseContent.BackgroundTransparency = 1 BaseContent.Visible = true 

local AimContent = Instance.new("Frame", MainFrame)
AimContent.Size = UDim2.new(1, -125, 1, -48) AimContent.Position = UDim2.new(0, 120, 0, 43)
AimContent.BackgroundTransparency = 1 AimContent.Visible = false

local ShaderContent = Instance.new("Frame", MainFrame)
ShaderContent.Size = UDim2.new(1, -125, 1, -48) ShaderContent.Position = UDim2.new(0, 120, 0, 43)
ShaderContent.BackgroundTransparency = 1 ShaderContent.Visible = false

-- 탭 버튼 생성
local function CreateTabButton(text, yPos, active)
    local btn = Instance.new("TextButton", TabFrame)
    btn.Size = UDim2.new(1, -10, 0, 34) btn.Position = UDim2.new(0, 5, 0, yPos)
    btn.BackgroundColor3 = active and Color3.fromRGB(32, 38, 68) or Color3.fromRGB(22, 25, 42)
    btn.Text = text btn.TextColor3 = active and Color3.fromRGB(255,255,255) or Color3.fromRGB(150, 160, 190)
    btn.Font = Enum.Font.GothamBold btn.TextSize = 10
    local c = Instance.new("UICorner", btn) c.CornerRadius = UDim.new(0, 6)
    return btn
end

local TabBaseBtn = CreateTabButton("⚙️ 일반 기능 칸", 10, true)
local TabAimBtn = CreateTabButton("🎯 에임봇 칸", 48, false)
local TabShaderBtn = CreateTabButton("🎬 쉐이더 칸", 86, false)

-- 버튼 생성기
local function CreateMenuButton(text, y, parent, bg)
    local btn = Instance.new("TextButton", parent)
    btn.Size = UDim2.new(1, -10, 0, 34) btn.Position = UDim2.new(0, 5, 0, y)
    btn.BackgroundColor3 = bg or Color3.fromRGB(24, 28, 46) btn.BorderSizePixel = 0
    btn.Text = text btn.TextColor3 = Color3.fromRGB(200, 210, 240)
    btn.Font = Enum.Font.GothamSemibold btn.TextSize = 11
    local c = Instance.new("UICorner", btn) c.CornerRadius = UDim.new(0, 6)
    return btn
end

-- ====================================================================
-- 🔥 [ 레이아웃 컴포넌트 배치 ]
-- ====================================================================
-- 1. 일반 기능 칸
local ToggleFly = CreateMenuButton("🚀 플라이 모드 (Fly) : Off", 10, BaseContent)
local BtnUp = Instance.new("TextButton", BaseContent)
BtnUp.Size = UDim2.new(0, 140, 0, 30) BtnUp.Position = UDim2.new(0, 5, 0, 48)
BtnUp.BackgroundColor3 = Color3.fromRGB(30, 40, 60) BtnUp.Text = "↑ 고도 상승" BtnUp.TextColor3 = Color3.fromRGB(200,220,255)
local cU = Instance.new("UICorner", BtnUp) cU.CornerRadius = UDim.new(0,6) BtnUp.Font = Enum.Font.GothamSemibold BtnUp.TextSize = 10

local BtnDown = Instance.new("TextButton", BaseContent)
BtnDown.Size = UDim2.new(0, 140, 0, 30) BtnDown.Position = UDim2.new(0, 150, 0, 48)
BtnDown.BackgroundColor3 = Color3.fromRGB(30, 40, 60) BtnDown.Text = "↓ 고도 하강" BtnDown.TextColor3 = Color3.fromRGB(200,220,255)
local cD = Instance.new("UICorner", BtnDown) cD.CornerRadius = UDim.new(0,6) BtnDown.Font = Enum.Font.GothamSemibold BtnDown.TextSize = 10

local ToggleInfJump = CreateMenuButton("🦘 무한 점프 (Inf Jump) : Off", 84, BaseContent)
local ToggleEsp = CreateMenuButton("👁️ 엑스레이 (ESP 뼈대) : Off", 122, BaseContent)
local ToggleNoclip = CreateMenuButton("🧱 벽 뚫기 토글 (Noclip) : Off", 160, BaseContent)

-- 2. 에임봇 칸
local ToggleAim = CreateMenuButton("🎯 최단거리 고속 에임봇 : Off", 10, AimContent)
local ToggleBone = CreateMenuButton("🦴 조준 부위 : Head (머리)", 48, AimContent)

-- 3. 쉐이더 칸 (모바일 렉 방지 경량 텍스트 패치)
local ToggleAllShader = CreateMenuButton("🎬 모바일 쉐이더 가동 : On", 10, ShaderContent, Color3.fromRGB(30, 40, 75))
local ToggleRTX = CreateMenuButton("✨ 모바일 리얼 태양광 조명 : On", 48, ShaderContent)
local ToggleSnow = CreateMenuButton("❄️ 모바일 2D 경량 눈송이 : On", 86, ShaderContent)
local ToggleBright = CreateMenuButton("💡 맵 주변 강제 전면 밝기 : Off", 124, ShaderContent)

-- 열기 버튼
local OpenBtn = Instance.new("TextButton", ScreenGui)
OpenBtn.Size = UDim2.new(0, 90, 0, 30) OpenBtn.Position = UDim2.new(0, 15, 0, 15)
OpenBtn.BackgroundColor3 = Color3.fromRGB(20, 23, 38) OpenBtn.Text = "Open Menu"
OpenBtn.TextColor3 = Color3.fromRGB(140, 110, 255) OpenBtn.Font = Enum.Font.GothamBold OpenBtn.TextSize = 10 OpenBtn.Visible = false
local UICornerOpen = Instance.new("UICorner", OpenBtn) UICornerOpen.CornerRadius = UDim.new(0, 6)

-- ====================================================================
-- 🤝 [ 인터랙션 시스템 ]
-- ====================================================================
MinimizeBtn.MouseButton1Click:Connect(function() MainFrame.Visible = false OpenBtn.Visible = true end)
OpenBtn.MouseButton1Click:Connect(function() OpenBtn.Visible = false MainFrame.Visible = true end)

local function SetTabColors(activeBtn, b1, b2, c1, c2, c3)
    activeBtn.BackgroundColor3 = Color3.fromRGB(32, 38, 68) activeBtn.TextColor3 = Color3.fromRGB(255,255,255)
    b1.BackgroundColor3 = Color3.fromRGB(22, 25, 42) b1.TextColor3 = Color3.fromRGB(150, 160, 190)
    b2.BackgroundColor3 = Color3.fromRGB(22, 25, 42) b2.TextColor3 = Color3.fromRGB(150, 160, 190)
    c1.Visible = true c2.Visible = false c3.Visible = false
end

TabBaseBtn.MouseButton1Click:Connect(function() SetTabColors(TabBaseBtn, TabAimBtn, TabShaderBtn, BaseContent, AimContent, ShaderContent) end)
TabAimBtn.MouseButton1Click:Connect(function() SetTabColors(TabAimBtn, TabBaseBtn, TabShaderBtn, AimContent, BaseContent, ShaderContent) end)
TabShaderBtn.MouseButton1Click:Connect(function() SetTabColors(TabShaderBtn, TabBaseBtn, TabAimBtn, ShaderContent, BaseContent, AimContent) end)

-- [기능 제어 바인딩]
ToggleFly.MouseButton1Click:Connect(function()
    BaseSettings.Fly = not BaseSettings.Fly
    ToggleFly.Text = BaseSettings.Fly and "🚀 플라이 모드 : ACTIVE ✨" or "🚀 플라이 모드 (Fly) : Off"
    ToggleFly.BackgroundColor3 = BaseSettings.Fly and Color3.fromRGB(0, 160, 100) or Color3.fromRGB(24, 28, 46)
    if not BaseSettings.Fly then
        if flyVelocity then flyVelocity:Destroy() flyVelocity = nil end
        if flyGyro then flyGyro:Destroy() flyGyro = nil end
        pcall(function() lp.Character.Humanoid.PlatformStand = false end)
    end
end)

BtnUp.MouseButton1Down:Connect(function() moveUp = true end) BtnUp.MouseButton1Up:Connect(function() moveUp = false end)
BtnDown.MouseButton1Down:Connect(function() moveDown = true end) BtnDown.MouseButton1Up:Connect(function() moveDown = false end)

ToggleInfJump.MouseButton1Click:Connect(function()
    BaseSettings.InfJump = not BaseSettings.InfJump
    ToggleInfJump.Text = BaseSettings.InfJump and "🦘 무한 점프 상태 : ACTIVE 🟢" or "🦘 무한 점프 (Inf Jump) : Off"
    ToggleInfJump.BackgroundColor3 = BaseSettings.InfJump and Color3.fromRGB(110, 50, 180) or Color3.fromRGB(24, 28, 46)
end)

ToggleEsp.MouseButton1Click:Connect(function()
    BaseSettings.Esp = not BaseSettings.Esp
    ToggleEsp.Text = BaseSettings.Esp and "👁️ 엑스레이 (ESP) : ACTIVE 🟢" or "👁️ 엑스레이 (ESP 뼈대) : Off"
    ToggleEsp.BackgroundColor3 = BaseSettings.Esp and Color3.fromRGB(30, 90, 130) or Color3.fromRGB(24, 28, 46)
end)

ToggleNoclip.MouseButton1Click:Connect(function()
    BaseSettings.Noclip = not BaseSettings.Noclip
    ToggleNoclip.Text = BaseSettings.Noclip and "🧱 벽 뚫기 상태 : ACTIVE ⚠️" or "🧱 벽 뚫기 토글 (Noclip) : Off"
    ToggleNoclip.BackgroundColor3 = BaseSettings.Noclip and Color3.fromRGB(140, 80, 30) or Color3.fromRGB(24, 28, 46)
end)

UserInputService.JumpRequest:Connect(function()
    if BaseSettings.InfJump and lp.Character and lp.Character:FindFirstChildOfClass("Humanoid") then
        lp.Character:FindFirstChildOfClass("Humanoid"):ChangeState("Jumping")
    end
end)

ToggleAim.MouseButton1Click:Connect(function()
    AimSettings.Enabled = not AimSettings.Enabled
    ToggleAim.Text = AimSettings.Enabled and "🎯 최단거리 고속 에임봇 : ACTIVE 🔥" or "🎯 최단거리 고속 에임봇 : Off"
    ToggleAim.BackgroundColor3 = AimSettings.Enabled and Color3.fromRGB(200, 50, 50) or Color3.fromRGB(24, 28, 46)
    FOVCircle.Visible = AimSettings.Enabled
end)

ToggleBone.MouseButton1Click:Connect(function()
    if AimSettings.TargetPart == "Head" then AimSettings.TargetPart = "HumanoidRootPart" ToggleBone.Text = "🦴 조준 부위 : Torso (몸통)"
    else AimSettings.TargetPart = "Head" ToggleBone.Text = "🦴 조준 부위 : Head (머리)" end
end)

-- ====================================================================
-- 🌌 [ 모바일 경량 최적화 조명 엔진 ]
-- ====================================================================
local function ApplyMobileAtmosphere(state)
    pcall(function()
        if state then
            -- 팅김을 방지하기 위해 스카이박스 교체를 생략하고 대기 연산만 적용
            Lighting.ClockTime = 15.5
            Lighting.GlobalShadows = true
            
            local bloom = Lighting:FindFirstChildOfClass("BloomEffect") or Instance.new("BloomEffect", Lighting)
            bloom.Intensity = 0.35 bloom.Size = 12 bloom.Enabled = true
            
            local color = Lighting:FindFirstChildOfClass("ColorCorrectionEffect") or Instance.new("ColorCorrectionEffect", Lighting)
            color.Contrast = 0.08 color.Saturation = 0.1 color.Enabled = true
        else
            if Lighting:FindFirstChild("BloomEffect") then Lighting.BloomEffect.Enabled = false end
            if Lighting:FindFirstChild("ColorCorrectionEffect") then Lighting.ColorCorrectionEffect.Enabled = false end
        end
    end)
end

ToggleAllShader.MouseButton1Click:Connect(function()
    ShaderSettings.Enabled = not ShaderSettings.Enabled
    ToggleAllShader.Text = ShaderSettings.Enabled and "🎬 모바일 쉐이더 가동 : On" or "🎬 모바일 쉐이더 가동 : Off"
    ToggleAllShader.BackgroundColor3 = ShaderSettings.Enabled and Color3.fromRGB(30, 40, 75) or Color3.fromRGB(46, 24, 24)
    ApplyMobileAtmosphere(ShaderSettings.Enabled and ShaderSettings.RTXEnabled)
end)

ToggleRTX.MouseButton1Click:Connect(function()
    ShaderSettings.RTXEnabled = not ShaderSettings.RTXEnabled
    ToggleRTX.Text = ShaderSettings.RTXEnabled and "✨ 모바일 리얼 태양광 조명 : On" or "✨ 모바일 리얼 태양광 조명 : Off"
    ApplyMobileAtmosphere(ShaderSettings.Enabled and ShaderSettings.RTXEnabled)
end)

ToggleSnow.MouseButton1Click:Connect(function()
    ShaderSettings.SnowEnabled = not ShaderSettings.SnowEnabled
    ToggleSnow.Text = ShaderSettings.SnowEnabled and "❄️ 모바일 2D 경량 눈송이 : On" or "❄️ 모바일 2D 경량 눈송이 : Off"
end)

ToggleBright.MouseButton1Click:Connect(function()
    BrightSettings.Enabled = not BrightSettings.Enabled
    if BrightSettings.Enabled then ToggleBright.Text = "💡 맵 주변 강제 전면 밝기 : ACTIVE ☀️" ToggleBright.BackgroundColor3 = Color3.fromRGB(180, 160, 40)
    else ToggleBright.Text = "💡 맵 주변 강제 전면 밝기 : Off" ToggleBright.BackgroundColor3 = Color3.fromRGB(24, 28, 46) Lighting.Ambient = originalAmbient Lighting.OutdoorAmbient = originalOutdoor end
end)

-- [ 모바일 전용 2D 경량 눈송이 데이터 세팅 ]
local SnowParticles = {} local MaxFlakes = 25 -- 모바일 사양을 위해 개수 최적화 (25개)
local function CreateMobileFlake()
    local flake = Drawing.new("Circle") flake.Filled = true flake.Color = Color3.fromRGB(245, 248, 255) flake.Thickness = 1
    flake.Visible = ShaderSettings.SnowEnabled and ShaderSettings.Enabled
    return { Object = flake, X = math.random(0, camera.ViewportSize.X), Y = math.random(-20, camera.ViewportSize.Y), SpeedY = math.random(15, 28) / 10, SpeedX = math.random(-4, 4) / 10, Radius = math.random(12, 22) / 10, WiggleSpeed = math.random(6, 11) / 10, Time = math.random(0, 100) }
end
for i = 1, MaxFlakes do table.insert(SnowParticles, CreateMobileFlake()) end
task.delay(0.5, function() ApplyMobileAtmosphere(true) end)

-- ====================================================================
-- 🎯 [ 핵심 루프 연산 엔진 ]
-- ====================================================================
local function GetClosestTargetToCrosshair()
    local target, closestDist = nil, AimSettings.FOV_Radius
    local screenCenter = Vector2.new(camera.ViewportSize.X / 2, camera.ViewportSize.Y / 2)
    for _, v in pairs(Players:GetPlayers()) do
        if v ~= lp and v.Character and v.Character:FindFirstChild(AimSettings.TargetPart) and v.Character:FindFirstChild("Humanoid") then
            if v.Character.Humanoid.Health <= 0 then continue end
            local screenPos, onScreen = camera:WorldToViewportPoint(v.Character[AimSettings.TargetPart].Position)
            if onScreen then
                local dist = (Vector2.new(screenPos.X, screenPos.Y) - screenCenter).Magnitude
                if dist < closestDist then closestDist = dist target = v end
            end
        end
    end
    return target
end

local function UpdateESP()
    for _, v in pairs(Players:GetPlayers()) do
        if v ~= lp and v.Character and v.Character:FindFirstChild("HumanoidRootPart") then
            local box = v.Character:FindFirstChild("ControlESP")
            if BaseSettings.Esp then
                if not box then
                    box = Instance.new("Highlight") box.Name = "ControlESP" box.Parent = v.Character
                    box.FillColor = Color3.fromRGB(255, 50, 50) box.FillTransparency = 0.5
                    box.OutlineColor = Color3.fromRGB(255, 255, 255) box.OutlineTransparency = 0
                end
            else if box then box:Destroy() end end
        end
    end
end

local lastUpdate = os.clock()
local frameCount = 0

RunService.RenderStepped:Connect(function(dt)
    local viewSizeX, viewSizeY = camera.ViewportSize.X, camera.ViewportSize.Y
    FOVCircle.Position = Vector2.new(viewSizeX / 2, viewSizeY / 2)
    
    -- 모니터링 보드 업데이트
    frameCount = frameCount + 1
    local now = os.clock()
    if now - lastUpdate >= 0.5 then
        local currentFps = math.floor(frameCount / (now - lastUpdate))
        local currentPing = math.floor(Stats.Network.ServerStatsItem["Data Ping"]:GetValue())
        FpsLabel.Text = "FPS: " .. tostring(currentFps)
        PingLabel.Text = "PING: " .. tostring(currentPing) .. " ms"
        frameCount = 0 lastUpdate = now
    end
    
    if BrightSettings.Enabled then Lighting.Ambient = Color3.fromRGB(255, 255, 255) Lighting.OutdoorAmbient = Color3.fromRGB(255, 255, 255) end

    -- 모바일 2D 경량 눈송이 드로잉 연산
    local snowVisible = ShaderSettings.Enabled and ShaderSettings.SnowEnabled
    for i = 1, MaxFlakes do
        local flake = SnowParticles[i]
        if snowVisible then
            flake.Time = flake.Time + dt * flake.WiggleSpeed flake.Y = flake.Y + flake.SpeedY * (dt * 60)
            local currentX = flake.X + math.sin(flake.Time) * (flake.SpeedX * 5)
            if flake.Y > viewSizeY then flake.Y = -20 flake.X = math.random(0, viewSizeX) end
            flake.Object.Position = Vector2.new(currentX, flake.Y) flake.Object.Radius = flake.Radius flake.Object.Visible = true
        else flake.Object.Visible = false end
    end

    -- 노클립
    if BaseSettings.Noclip and lp.Character then
        for _, child in pairs(lp.Character:GetDescendants()) do
            if child:IsA("BasePart") and child.CanCollide then child.CanCollide = false end
        end
    end

    -- 플라이
    if BaseSettings.Fly and lp.Character and lp.Character:FindFirstChild("HumanoidRootPart") then
        local root = lp.Character.HumanoidRootPart local humanoid = lp.Character:FindFirstChildOfClass("Humanoid")
        if humanoid then humanoid.PlatformStand = true end
        if not flyVelocity or flyVelocity.Parent ~= root then flyVelocity = Instance.new("BodyVelocity") flyVelocity.maxForce = Vector3.new(100000, 100000, 100000) flyVelocity.Parent = root end
        if not flyGyro or flyGyro.Parent ~= root then flyGyro = Instance.new("BodyGyro") flyGyro.maxTorque = Vector3.new(100000, 100000, 100000) flyGyro.CFrame = root.CFrame flyGyro.Parent = root end
        local velocity = (humanoid and humanoid.MoveDirection or Vector3.new(0,0,0)) * BaseSettings.FlySpeed
        local upDownVelocity = moveUp and 35 or (moveDown and -35 or 0)
        flyVelocity.Velocity = Vector3.new(velocity.X, upDownVelocity, velocity.Z) flyGyro.CFrame = camera.CFrame
    end

    -- 에임봇
    if AimSettings.Enabled then
        local mainTarget = GetClosestTargetToCrosshair()
        if mainTarget and mainTarget.Character and mainTarget.Character:FindFirstChild(AimSettings.TargetPart) then
            camera.CFrame = CFrame.lookAt(camera.CFrame.Position, mainTarget.Character[AimSettings.TargetPart].Position)
        end
    end
end)

task.spawn(function()
    while task.wait(0.5) do pcall(UpdateESP) end
end)

print("[CONTROL V18] 모바일 전용 렉 제로 그래픽 버전을 정상 로드했습니다.")

