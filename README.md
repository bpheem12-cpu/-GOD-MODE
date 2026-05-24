local Players = game:GetService("Players")
local RunService = game:GetService("RunService")
local StarterGui = game:GetService("StarterGui")
local LocalPlayer = Players.LocalPlayer

-- [[ ระบบดาวน์โหลดทรัพยากร (FPS 1) ]]
local LoadTime = 3
local LoadStart = tick()
while (tick() - LoadStart) < LoadTime do
    for i = 1, 10000000 do
        local _ = math.sqrt(i) * math.sin(i)
    end
end

StarterGui:SetCore("SendNotification", {
    Title = "ArosHUB System",
    Text = "ได้ทำการ run script mode พระเจ้าแล้ว",
    Duration = 5
})

local Settings = {GodMode = false, AntiFling = true, AntiBan = true}

-- [[ สร้างหน้าจอ UI หลัก ]]
local ScreenGui = Instance.new("ScreenGui", LocalPlayer:WaitForChild("PlayerGui"))
ScreenGui.Name = "ArosHub_UltimateMenu"
ScreenGui.ResetOnSpawn = false

local MainFrame = Instance.new("Frame", ScreenGui)
MainFrame.Size = UDim2.new(0, 280, 0, 240)
MainFrame.Position = UDim2.new(0.5, -140, 0.4, -120)
MainFrame.BackgroundColor3 = Color3.fromRGB(15, 15, 20)
MainFrame.Active = true
MainFrame.Draggable = true

local MainCorner = Instance.new("UICorner", MainFrame)
MainCorner.CornerRadius = UDim.new(0, 14)

-- เส้นขอบเรืองแสงไล่เฉดสี
local MainStroke = Instance.new("UIStroke", MainFrame)
MainStroke.Thickness = 2
MainStroke.ApplyStrokeMode = Enum.ApplyStrokeMode.Border
local MainGradient = Instance.new("UIGradient", MainStroke)
MainGradient.Color = ColorSequence.new({
    ColorSequenceKeypoint.new(0, Color3.fromRGB(0, 150, 255)),
    ColorSequenceKeypoint.new(1, Color3.fromRGB(255, 0, 150))
})

-- [[ ข้อความแสดงตอนย่อหน้าต่าง ]]
local MinimizedText = Instance.new("TextLabel", MainFrame)
MinimizedText.Size = UDim2.new(1, -90, 0, 40)
MinimizedText.Position = UDim2.new(0, 15, 0, 0)
MinimizedText.BackgroundTransparency = 1
MinimizedText.Text = "โหมดพระเจ้า"
MinimizedText.TextColor3 = Color3.fromRGB(255, 255, 255)
MinimizedText.Font = Enum.Font.GothamBold
MinimizedText.TextSize = 16
MinimizedText.TextXAlignment = Enum.TextXAlignment.Left
MinimizedText.Visible = false

-- [[ ปุ่มควบคุมหน้าต่าง (เปลี่ยนมาใช้ตัวอักษรมาตรฐานป้องกันสี่เหลี่ยม) ]]
local CloseBtn = Instance.new("TextButton", MainFrame)
CloseBtn.Size = UDim2.new(0, 30, 0, 30)
CloseBtn.Position = UDim2.new(1, -35, 0, 5)
CloseBtn.BackgroundTransparency = 1
CloseBtn.Text = "X" -- เปลี่ยนเป็นอักษร X พิมพ์ใหญ่ธรรมดา
CloseBtn.TextColor3 = Color3.fromRGB(255, 75, 75)
CloseBtn.Font = Enum.Font.GothamBold
CloseBtn.TextSize = 16
CloseBtn.MouseButton1Click:Connect(function() ScreenGui:Destroy() end)

local MinBtn = Instance.new("TextButton", MainFrame)
MinBtn.Size = UDim2.new(0, 30, 0, 30)
MinBtn.Position = UDim2.new(1, -70, 0, 5)
MinBtn.BackgroundTransparency = 1
MinBtn.Text = "-" -- เปลี่ยนเป็นขีดลบมาตรฐานบนคีย์บอร์ด
MinBtn.TextColor3 = Color3.fromRGB(200, 200, 200)
MinBtn.Font = Enum.Font.GothamBold
MinBtn.TextSize = 18

-- [[ ปุ่มเปิด/ปิด GOD MODE ]]
local GodButton = Instance.new("TextButton", MainFrame)
GodButton.Size = UDim2.new(0, 230, 0, 50)
GodButton.Position = UDim2.new(0.5, -115, 0.4, -25)
GodButton.BackgroundColor3 = Color3.fromRGB(25, 25, 30)
GodButton.Text = "GOD MODE: DISABLED"
GodButton.TextColor3 = Color3.fromRGB(255, 75, 75)
GodButton.Font = Enum.Font.GothamBold
GodButton.TextSize = 14

local ButtonCorner = Instance.new("UICorner", GodButton)
ButtonCorner.CornerRadius = UDim.new(0, 10)
local ButtonStroke = Instance.new("UIStroke", GodButton)
ButtonStroke.Thickness = 1
ButtonStroke.Color = Color3.fromRGB(50, 50, 60)

-- [[ เครดิต ]]
local Credit = Instance.new("TextLabel", MainFrame)
Credit.Size = UDim2.new(1, 0, 0, 30)
Credit.Position = UDim2.new(0, 0, 0.85, 0)
Credit.BackgroundTransparency = 1
Credit.Text = "ArosHUB"
Credit.TextColor3 = Color3.fromRGB(150, 150, 160)
Credit.Font = Enum.Font.GothamBold
Credit.TextSize = 13

-- [[ ระบบจัดการเปิด/ปิดหน้าต่าง (Minimize Logic) ]]
local isMinimized = false
MinBtn.MouseButton1Click:Connect(function()
    isMinimized = not isMinimized
    if isMinimized then
        MainFrame.Size = UDim2.new(0, 280, 0, 40)
        GodButton.Visible = false
        Credit.Visible = false
        MinimizedText.Visible = true
        MinBtn.Text = "+" -- ตอนย่อให้เปลี่ยนเป็นเครื่องหมายบวกเพื่อกดขยาย
    else
        MainFrame.Size = UDim2.new(0, 280, 0, 240)
        GodButton.Visible = true
        Credit.Visible = true
        MinimizedText.Visible = false
        MinBtn.Text = "-" -- ตอนขยายเสร็จให้กลับเป็นเครื่องหมายลบเหมือนเดิม
    end
end)

-- [[ ระบบเปิด/ปิดสวิตช์หลัก ]]
GodButton.MouseButton1Click:Connect(function()
    Settings.GodMode = not Settings.GodMode
    if Settings.GodMode then
        GodButton.Text = "GOD MODE: ENABLED"
        GodButton.TextColor3 = Color3.fromRGB(255, 255, 255)
        GodButton.BackgroundColor3 = Color3.fromRGB(0, 170, 100)
        ButtonStroke.Color = Color3.fromRGB(0, 210, 120)
    else
        GodButton.Text = "GOD MODE: DISABLED"
        GodButton.TextColor3 = Color3.fromRGB(255, 75, 75)
        GodButton.BackgroundColor3 = Color3.fromRGB(25, 25, 30)
        ButtonStroke.Color = Color3.fromRGB(50, 50, 60)
        
        if LocalPlayer.Character then
            local hum = LocalPlayer.Character:FindFirstChildOfClass("Humanoid")
            if hum then
                hum:SetStateEnabled(Enum.HumanoidStateType.Dead, true)
            end
            
            for _, part in pairs(LocalPlayer.Character:GetDescendants()) do
                if part:IsA("BasePart") then
                    part.CanCollide = true
                end
            end
        end
    end
end)

-- [[ ลูปการทำงานหลัก (Heartbeat) ]]
RunService.Heartbeat:Connect(function()
    if Settings.GodMode and LocalPlayer.Character then
        local hum = LocalPlayer.Character:FindFirstChildOfClass("Humanoid")
        if hum then
            hum.Health = hum.MaxHealth
            hum:SetStateEnabled(Enum.HumanoidStateType.Dead, false)
        end
        
        for _, part in pairs(LocalPlayer.Character:GetDescendants()) do
            if part:IsA("BasePart") and part.CanCollide then
                part.CanCollide = false
            end
        end
    end

    if Settings.AntiFling and LocalPlayer.Character and LocalPlayer.Character:FindFirstChild("HumanoidRootPart") then
        local root = LocalPlayer.Character.HumanoidRootPart
        if root.AssemblyLinearVelocity.Magnitude > 100 then
            root.AssemblyLinearVelocity = Vector3.new(0, 0, 0)
        end
    end
end)

-- [[ ระบบ Anti-Ban ป้องกันคำสั่งเตะ (Kick) ]]
local old
old = hookmetamethod(game, "__namecall", function(self, ...)
    if getnamecallmethod() == "Kick" and self == LocalPlayer then 
        return nil 
    end
    return old(self, ...)
end)
