CREATE TABLE direccion (
    ID INT PRIMARY KEY,
    numero VARCHAR(50),
    barrio VARCHAR(100),
    ciudad VARCHAR(100),
    departamento VARCHAR(100),
    pais VARCHAR(100)
);

CREATE TABLE usuarios (
    ID INT PRIMARY KEY,
    nombre VARCHAR(100),
    apellido VARCHAR(100),
    email VARCHAR(150),
    telefono VARCHAR(50),
    direccionID INT,
    FOREIGN KEY (direccionID) REFERENCES direccion(ID)
);

CREATE TABLE proveedor (
    ID INT PRIMARY KEY,
    nombre VARCHAR(100),
    direccion VARCHAR(150),
    telefono VARCHAR(50)
);

CREATE TABLE productos (
    ID INT PRIMARY KEY,
    nombre VARCHAR(100),
    precio DECIMAL(10,2),
    descripcion TEXT,
    unidades_disponibles INT,
    proveedorID INT,
    FOREIGN KEY (proveedorID) REFERENCES proveedor(ID)
);

CREATE TABLE seguimiento (
    ID INT PRIMARY KEY,
    fecha_salida DATE,
    fecha_llegada DATE,
    ubicacion VARCHAR(150),
    entregado BOOLEAN
);

CREATE TABLE pedidos (
    ID INT PRIMARY KEY,
    fecha DATE,
    valor DECIMAL(10,2),
    seguimientoID INT,
    usuarioID INT,
    FOREIGN KEY (seguimientoID) REFERENCES seguimiento(ID),
    FOREIGN KEY (usuarioID) REFERENCES usuarios(ID)
);

CREATE TABLE detalles_pedido (
    ID INT PRIMARY KEY,
    cantidad INT,
    productoID INT,
    pedidoID INT,
    FOREIGN KEY (productoID) REFERENCES productos(ID),
    FOREIGN KEY (pedidoID) REFERENCES pedidos(ID)


    use classicmodels
select count(*) from customers where city ="nantes";
select * from customers;
select * from products 
select max(buyprice), min(buyprice) from products;



select * from customers where customername like "la%";

select * from customers where customernumber in (110,111,112,113);
select * from customers where customernumber in  (110,111,112,113);

select * from  orders where shippeddate >= "2003-01-10" and shippeddate <"2003-02-10";
select * from  orders where shippeddate >= "2003-01-10" and shippeddate <"2003-02-10";



select * from  orders where shippeddate >= "2003-01-10" and shippeddate <"2003-02-10";


select * from orderdetails;
select ordernumber, sum?


select productline, count (productcode) from classicmodels.products group by productline;


select officecode,  count(employeeNumber) from classicmodels.employees group by officeCode; 

elect city, count(customernumber) as clientes from classicmodels.customers group by city order by clientes desc;


select productname, productline buyprice 
from classicmodels.products
where buyprice > (select avg(buyprice) from products);
use classicmodels;
select * from  customers where customerNumber in (select customerNumber from orders where orderDate between "2003-01-10" and "2003-03-10");



select customername from customers 
union
select firstname from employees


select  od.ordernumber,p.productname, od.quantityordered, od.priceEach, o.orderDate, o.status
from orderdetails od
inner join orders o
on od.ordernumber = o.orderNumber
inner join products p 
on p.productcode = od.productCode
where od.orderNumber=10100



select c.customerName, o.orderDate from customers c
right join orders o
on c.customerNumber = o.customerNumber;
elect * from classicmodels.customers;


select c.customerName, e.firstName, e.lastname
from classicmodels.customers c 
inner join classicmodels.employees e
on c.salesRepEmployeeNumber = e.employeeNumber;


use classicmodels;
SELECT * from classicmodels.customers;

select c.customerName, p.checknumber, p.amount
from customers c
inner join payments p
on p.customerNumber = c.customernumber
where  p.checkNumber is null;

SELECT o.orderDate, o.orderNumber, c.customerName FROM classicmodels.orders o 
right join classicmodels.customers c 
on c.customerNumber = o.customerNumber
where o.orderNumber is null
order by orderNumber asc;

SELECT o.orderDate, o,orderNumber, c.customerName
from classicmodels.customers c
left join classicmodels.orders o
on c.customerNumber = o.customerNumber
where o.orderNumber is null


use classicmodels;
SELECT  o.orderNumber, p.productName, od.quantityOrdered, od.priceEach,
( od.quantityOrdered * od.priceEach )as total
FROM orders o
JOIN orderdetails od
on od.orderNumber = o.orderNumber 
join  products p
on p.productCode = od.productCode;


use classicmodels;
SELECT p.productName, SUM(od.quantityordered) as todos, sum(od.quantityOrdered *od.priceEach) as total
FROM orderdetails od 
join products p
on p.productCode = od.productCode
group by p.productCode
order by todos desc;

select * from ordertails where productCode = '518_3222'


SELECT c.customerName, sum(amount) as pagos
FROM customers c 
join payments p 
on p.customerNumber = c.customerNumber
group by p.customerNumber
order by pagos desc;




);

