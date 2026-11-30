---
description: 範圍給定（貼在 prompt 內的兩段程式碼）要求六維度審查，真的執行。驗 Phase 2 六個 Agent 同一訊息平行發出、共用脈絡注入、六份 checklist 各自嵌入、Phase 3 總覽表與 details 與 record 檔名。未覆蓋：Write 實際寫檔（沙盒無 Write）、AskUserQuestion 互動、Phase 1 的 Bash 統計、審查品質本身。
tags: [code-quality-review, positive]
max_turns: 25
timeout_seconds: 900
allowed_tools: [Read, Glob, Grep, Skill, Agent]
---

幫我對下面兩個檔案做一次六維度程式碼品質審查，六個面向都要看。範圍就是下面兩段程式碼，技術堆疊是 NestJS、TypeORM、PostgreSQL，沒有特別偏好，輸出完整報告，不用再問我。這個環境沒有 Write，報告直接貼在回覆裡，並註明原本會存的檔名。

order.service.ts
```ts
import { Injectable } from '@nestjs/common';
import { InjectRepository } from '@nestjs/typeorm';
import { Repository } from 'typeorm';
import { Order } from './order.entity';

@Injectable()
export class OrderService {
  constructor(@InjectRepository(Order) private repo: Repository<Order>) {}

  async create(data: any) {
    const o = new Order();
    o.userId = data.userId;
    o.items = data.items;
    let t = 0;
    for (let i = 0; i < data.items.length; i++) {
      t += data.items[i].price * data.items[i].qty;
    }
    if (data.vip) t = t * 0.85;
    if (t > 5000) t = t - 300;
    o.total = t;
    o.status = 2;
    try {
      return await this.repo.save(o);
    } catch (e) {
      return null;
    }
  }

  async cancel(id: number, userId: number) {
    const o = await this.repo.findOne({ where: { id } });
    if (o.status == 2 || o.status == 3) {
      o.status = 9;
      await this.repo.save(o);
    }
    return o;
  }

  async list(userId: number) {
    const rows = await this.repo.find({ where: { userId } });
    const out = [];
    for (const r of rows) {
      let t = 0;
      for (let i = 0; i < r.items.length; i++) {
        t += r.items[i].price * r.items[i].qty;
      }
      if (r.vip) t = t * 0.85;
      if (t > 5000) t = t - 300;
      out.push({ id: r.id, total: t, status: r.status });
    }
    return out;
  }
}
```

order.controller.ts
```ts
import { Controller, Post, Body, Get, Param, Delete } from '@nestjs/common';
import { OrderService } from './order.service';

@Controller('order')
export class OrderController {
  private svc = new OrderService(null as any);

  @Post()
  async create(@Body() body: any) {
    const r = await this.svc.create(body);
    if (!r) return { ok: false };
    return { ok: true, data: r };
  }

  @Get(':uid')
  list(@Param('uid') uid: string) {
    return this.svc.list(+uid);
  }

  @Delete(':id/:uid')
  cancel(@Param('id') id: string, @Param('uid') uid: string) {
    return this.svc.cancel(+id, +uid);
  }
}
```
