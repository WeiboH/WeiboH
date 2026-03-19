# Kotlin 协程通信 和 Java 线程通信

下面用「通信模型 + 示例代码 + 选型建议」快速对比 Kotlin 协程与 Java 线程在并发通信上的常见做法。

---

## 1. 核心区别（先看结论）

- **Kotlin 协程通信**：更偏向“结构化并发 + 异步数据流”，常用 `Channel`、`Flow`、`StateFlow`、`SharedFlow`。
- **Java 线程通信**：更偏向“共享内存 + 阻塞同步”，常用 `wait/notify`、`BlockingQueue`、`Lock/Condition`。

简单说：
- 协程更像“轻量任务之间传消息/流数据”
- 线程更像“多个执行单元共享数据并协调访问”

---

## 2. Kotlin 协程通信

### 2.1 Channel（点对点消息）

```kotlin
import kotlinx.coroutines.*
import kotlinx.coroutines.channels.Channel

fun main() = runBlocking {
    val channel = Channel<String>()

    // 生产者
    launch {
        repeat(3) {
            channel.send("msg-$it")
        }
        channel.close()
    }

    // 消费者
    launch {
        for (msg in channel) {
            println("receive: $msg")
        }
    }
}
```

适合：生产者-消费者、任务管道。

### 2.2 StateFlow / SharedFlow（状态广播与事件广播）

```kotlin
import kotlinx.coroutines.*
import kotlinx.coroutines.flow.*

fun main() = runBlocking {
    val state = MutableStateFlow(0)

    val job1 = launch {
        state.collect { println("collector-1: $it") }
    }

    val job2 = launch {
        state.collect { println("collector-2: $it") }
    }

    repeat(3) {
        state.value = it + 1
        delay(100)
    }

    job1.cancel()
    job2.cancel()
}
```

适合：
- `StateFlow`：界面状态同步（总是有“当前值”）
- `SharedFlow`：一次性事件广播（比如通知、埋点事件）

---

## 3. Java 线程通信

### 3.1 wait/notify（基于对象监视器）

```java
class Shared {
    private int data;
    private boolean hasData = false;

    public synchronized void produce(int value) throws InterruptedException {
        while (hasData) {
            wait();
        }
        data = value;
        hasData = true;
        notifyAll();
    }

    public synchronized int consume() throws InterruptedException {
        while (!hasData) {
            wait();
        }
        hasData = false;
        notifyAll();
        return data;
    }
}
```

注意：`wait()`/`notifyAll()` 必须在 `synchronized` 代码块内使用，且通常用 `while` 防止虚假唤醒。

### 3.2 BlockingQueue（更推荐）

```java
import java.util.concurrent.*;

public class Demo {
    public static void main(String[] args) {
        BlockingQueue<String> queue = new LinkedBlockingQueue<>();

        new Thread(() -> {
            try {
                queue.put("hello");
            } catch (InterruptedException e) {
                Thread.currentThread().interrupt();
            }
        }).start();

        new Thread(() -> {
            try {
                String msg = queue.take();
                System.out.println("receive: " + msg);
            } catch (InterruptedException e) {
                Thread.currentThread().interrupt();
            }
        }).start();
    }
}
```

适合：多线程生产者-消费者场景，API 简洁、可维护性高。

---

## 4. 怎么选？

- **Android / Kotlin 项目**：优先协程（`Channel` + `Flow`），更符合现代异步编程风格。
- **纯 Java 老项目 / 底层线程控制**：优先 `BlockingQueue`、`Lock/Condition`（尽量少写裸 `wait/notify`）。
- **高并发通信**：优先使用库级并发容器与流式模型，减少手写锁和共享可变状态。

---

## 5. 一句话总结

- Kotlin 协程通信强调“**消息和数据流**”
- Java 线程通信强调“**锁和条件协调**”
- 生产环境里，尽量用更高层抽象（Flow/Queue）替代底层 wait/notify 细节
