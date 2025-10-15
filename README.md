-- // Painel móvel + Anti-Sentar
-- Feito por UGG Scripts

-- Cria a interface
local ScreenGui = Instance.new("ScreenGui")
local Frame = Instance.new("Frame")
local Title = Instance.new("TextLabel")

ScreenGui.Name = "PainelMovel"
ScreenGui.Parent = game:GetService("Players").LocalPlayer:WaitForChild("PlayerGui")

Frame.Name = "Painel"
Frame.Parent = ScreenGui
Frame.BackgroundColor3 = Color3.fromRGB(35, 35, 35)
Frame.BorderSizePixel = 0
Frame.Position = UDim2.new(0.4, 0, 0.4, 0)
Frame.Size = UDim2.new(0, 200, 0, 100)
Frame.Active = true
Frame.Draggable = true -- permite mover o painel

Title.Name = "Title"
Title.Parent = Frame
Title.BackgroundColor3 = Color3.fromRGB(25, 25, 25)
Title.Size = UDim2.new(1, 0, 0, 30)
Title.Text = "Painel - Anti Sentar"
Title.TextColor3 = Color3.fromRGB(255, 255, 255)
Title.Font = Enum.Font.SourceSansBold
Title.TextSize = 18

-- // Função Anti-Sentar
local player = game.Players.LocalPlayer

player.CharacterAdded:Connect(function(char)
	task.wait(1)
	local humanoid = char:WaitForChild("Humanoid")

	-- Detecta e impede o ato de sentar
	humanoid:GetPropertyChangedSignal("Sit"):Connect(function()
		if humanoid.Sit then
			humanoid.Sit = false
			game.StarterGui:SetCore("SendNotification", {
				Title = "⚠ Aviso",
				Text = "Sentar está desativado!",
				Duration = 2
			})
		end
	end)
end)

-- Para garantir que funcione no personagem atual
if player.Character then
	local humanoid = player.Character:FindFirstChild("Humanoid")
	if humanoid then
		humanoid:GetPropertyChangedSignal("Sit"):Connect(function()
			if humanoid.Sit then
				humanoid.Sit = false
				game.StarterGui:SetCore("SendNotification", {
					Title = "⚠ Aviso",
					Text = "Sentar está desativado!",
					Duration = 2
				})
			end
		end)
	end
end
