 数据库设计

 1. 用户信息表 (users)
存储购买商品的用户信息。

- id: 用户ID（自增主键）
- name: 用户姓名
- phone: 用户电话号码
- address: 用户地址

 2. 商品表 (products)
存储当前商品信息。

- id: 商品ID（自增主键）
- name: 商品名称
- description: 商品描述
- price: 商品价格
- image: 商品图片
- status: 商品状态（0: 上线, 1: 冻结）
- created_at: 创建时间


 3. 订单表 (orders)
存储用户下单信息。

- id: 订单ID（自增主键）
- user_id: 用户ID（外键，关联 users 表）
- product_id: 商品ID（外键，关联 products 表）
- status: 订单状态（0: 待交易, 1: 交易成功, 2: 交易失败）
- created_at: 创建时间


 4. 卖家信息表 (sellers)
卖家信息及管理密码。

- id: 卖家ID
- username: 卖家用户名
- password: 卖家密码


 5. 商品历史表 (product_history)
此表用于记录每次卖出的商品信息。

- id: 记录ID（自增主键）
- product_id: 商品ID（外键，关联 products 表）
- user_id: 用户ID（外键，关联 users 表）
- transaction_status: 交易状态（1: 成功, 2: 失败）
- transaction_time: 交易时间


 数据库操作说明
1. 发布商品：卖家在后台发布新商品，将商品信息插入 products 表中，初始状态为 status = 0（上线）。
   
2. 购买商品：当用户下单时，插入用户信息到 users 表，并创建订单，插入 orders 表，商品状态改为 status = 1（冻结）。

3. 交易成功或失败：根据线下交易结果，修改 orders 表中订单状态为 1（成功）或 2（失败），并将交易信息插入 product_history 表。如果交易失败，将商品状态改为 status = 0（恢复上线）；若交易成功，则从 products 表中移除该商品。

4. 修改卖家密码：在 sellers 表中修改卖家密码，建议使用加密方式存储密码。
