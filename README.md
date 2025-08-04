一个简单的对异步rabbitmq库aiopika的mq服务封装类，仿照java的spring rabbitmq的使用方式。

通过rabbit_mq_producer获取单例的生产者类

通过rabbitmq.consumer_register_list import rabbitMQConsumerRegister来获取全局消费者管理器

使用RabbitListener装饰器注册到全局消费者管理器中

# 用例

```python
@RabbitListener(consumer_name="direct_queue1消费者1号", queue_name="topic.queue1",
                auto_delete=False, durable=True,no_ack=True)
async def handle_message1(message_body: str):
    """处理接收到的消息"""
    await asyncio.sleep(0.1)  # 模拟处理延时
    print(f"direct_queue1消费者1号接收到消息: {message_body}")
    raise Exception("模拟异常")  # 模拟异常

```

# 启动方式

fastapi启动时需要传入lifespan事件管理器

```python
@asynccontextmanager
async def lifespan(app: FastAPI):
    """FastAPI lifespan事件管理器"""
    # 启动时执行
    print("启动RabbitMQ生产者...")
    await rabbit_mq_producer.connect()
    print("启动RabbitMQ消费者...")
    await rabbitMQConsumerRegister.start()
    yield
    # 关闭时执行
    print("关闭consumer_task...")
    await rabbitMQConsumerRegister.stop()

    await rabbit_mq_producer.disconnect()

```