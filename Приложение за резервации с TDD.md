
# Приложение за резервации с TDD

---

[[/images/Pasted_image_20240213210232.png]]

---

## Технологии

- NestJS
- Jest

---

[[/images/Pasted_image_20240213210437.png]]

---

## Изисквания

[ ] Успешно създадена резервация трябва не е потвърдена
[ ] Крайното време не трябва да е преди началното време
[ ] Крайното време трябва да е след началното време
[ ] ID на пациента трябва да се валидира

---

## Създаване на проект

- Нужни са ни:
  - Node.js
  - [Nest CLI](https://docs.nestjs.com/cli/overview)
- Използваме командата `nest new medical-appointment-app`

---

## Създаване на резервации

- Изпълняваме `nest g service Appointment`
- Това създава файловете `appointment.service` и `appointment.service.spec.ts`

---

## Създаване на тест

```js
import { Test, TestingModule } from '@nestjs/testing';
import { AppointmentService } from './appointment.service';
describe('AppointmentService', () => {
  let service: AppointmentService;
  beforeEach(async () => {
    const module: TestingModule = await Test.createTestingModule({
      providers: [AppointmentService],
    }).compile();
    service = module.get<AppointmentService>(AppointmentService);
  });
  it('should be defined', () => {
    expect(service).toBeDefined();
  });
  it('should schedule an unconfirmed appointment for a user on success', () => {
    const startTime = new Date('2022-01-01T14:00:00Z');
    const endTime = new Date('2022-01-01T15:00:00Z');
    const newAppointment = service.scheduleAppointment({
      patientId: 1,
      startTime,
      endTime,
    });
    expect(newAppointment).toEqual({
      patientId: 1,
      startTime,
      endTime,
      confirmed: false,
    });
  });
});
```

---

## Решаване на теста

```js
import { Injectable } from '@nestjs/common';
@Injectable()
export class AppointmentService {
  public scheduleAppointment(appointmentData: Record<string, any>) {
    return {
      ...appointmentData,
      confirmed: false,
    };
  }
}
```

---

## Рефакториране \[1/2\]

- Създаваме файл `appointment.model.ts`

```js
export interface Appointment {
  patientId: number;
  startTime: Date;
  endTime: Date;
  confirmed: boolean;
}
```

---

## Рефакториране \[2/2\]

- Променяме `appointment.service`

```js
import { Appointment } from './appointment.model';
export interface AppointmentInput {
  patientId: number;
  startTime: Date;
  endTime: Date;
}
export class AppointmentService {
  public scheduleAppointment(appointmentData: AppointmentInput): Appointment {
    // ... implementation
  }
}
```

---

## Продължаваме към следващият тест

```md
[x] An unconfirmed schedule should be created on success
[ ] The end time should not be before the start time
[ ] The end time should be after the start time
[ ] The patientId should be validated
```

[Хранилище с кода](https://github.com/yordan-vladov/nest-tdd)
