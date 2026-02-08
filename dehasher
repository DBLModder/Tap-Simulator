--// dehash
local ReplicatedStorage = game:GetService("ReplicatedStorage")
local Modules = ReplicatedStorage:WaitForChild("Modules")
local Network = require(Modules:WaitForChild("Network"))
if not Network then return end
for _, Value in getgc(true) do
    if type(Value) ~= "function" then continue end
    local Name = debug.info(Value, "n")
    if not EventHandler and Name:match("GetEventHandler") then
        EventHandler = Value
    elseif not FunctionHandler and Name:match("GetFunctionHandler") then
        FunctionHandler = Value
    end
    if EventHandler and FunctionHandler then
        break
    end
end
if EventHandler then
   Events = getupvalue(EventHandler, 1)
end
if FunctionHandler then
   Functions = getupvalue(FunctionHandler, 1)
end
for Name, Table in next, Events do
    if not Table.Remote then continue end
    Table.Remote.Name = Name
end
for Name, Table in next, Functions do
    if not Table.Remote then continue end
    Table.Remote.Name = Name
end
