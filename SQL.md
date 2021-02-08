Запросы на выборку данных

select * from suppliers where Person = true order by adress desc , supplier_name

select keeping.*, material.name_material from material, keeping, unit where name_unit = "name"

select unit.name_unit from unit where code_unit = (Select keeping.code_unit from keeping where price > avg(price))

select one.supplier_name , two.supplier_name from supplier one cross join supplier two where one.Bank = two.Bank

select keeping.supplier_name, material.*, keeping.* from supplier, material where keeping.code_material = (select material.name_material = "name")

Представления

create view Material_supplier as select material.*, supplier.* from material, supplier

create view Supplier_unit as select unit.*, supplier.* from unit, supplier

 Хранимые процедуры

create procedure Supplier_del (sup_id int) as begin delete from keeping where code_supplier = sup_id end 

create procedure get_keeping (mat_id int) as begin select keeping.*, suppliers.* from keeping, suppliers where keeping.code_material = mat_id end 

Триггеры

CREATE TRIGGER material_del ON material for DELETE AS if exist (SELECT * FROM keeping JOIN Deleted d ON d.code_material=keeping.code_material) BEGIN ROLLBACK TRAN END

CREATE TRIGGER keeping_insert ON keeping after insert AS if amount > max(amount) BEGIN ROLLBACK TRAN END