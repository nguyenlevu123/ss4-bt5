# Bai 5 - Thiet ke REST API cho he thong dat ve xe

## Phan 1 - API Spec

| HTTP Method | Endpoint URL | Mo ta | Request Body/Param | Response |
| --- | --- | --- | --- | --- |
| GET | `/api/v1/trips` | Lay danh sach tat ca chuyen xe co san | Khong bat buoc. Co the them `page`, `size` neu can phan trang | `200 OK` - danh sach `Trip` |
| GET | `/api/v1/trips/{tripId}` | Lay chi tiet mot chuyen xe theo ID | `PathVariable: tripId` | `200 OK` - `Trip`; `404 Not Found` neu khong ton tai |
| GET | `/api/v1/trips?from=Ha%20Noi&to=TP.HCM` | Tim chuyen xe theo tuyen duong | `RequestParam: from`, `to` | `200 OK` - danh sach `Trip` phu hop |
| POST | `/api/v1/trips/{tripId}/tickets` | Dat ve moi cho mot chuyen xe cu the | Body: `passengerName`, `phoneNumber`, `seatNumber` | `201 Created` - `Ticket` co `ticketId`, `tripId`, trang thai `BOOKED` |
| DELETE | `/api/v1/tickets/{ticketId}` | Huy ve da dat | `PathVariable: ticketId` | `200 OK` - message xac nhan huy ve; `404 Not Found` neu khong ton tai |
| PUT | `/api/v1/tickets/{ticketId}/passenger` | Cap nhat thong tin hanh khach tren ve | Body: `passengerName`, `phoneNumber` | `200 OK` - `Ticket` sau cap nhat; `404 Not Found` neu khong ton tai |

## Mau du lieu goi y

`Trip`:

```json
{
  "tripId": "TR001",
  "from": "Ha Noi",
  "to": "TP.HCM",
  "departureTime": "2026-06-01T08:00:00",
  "price": 750000,
  "availableSeats": 12
}
```

`Ticket`:

```json
{
  "ticketId": "TK001",
  "tripId": "TR001",
  "passengerName": "Nguyen Van A",
  "phoneNumber": "0901234567",
  "seatNumber": "A01",
  "status": "BOOKED"
}
```

## Phan 2 - Giai thich quyet dinh thiet ke

- `GET /api/v1/trips`: dung GET vi chi doc danh sach chuyen xe, khong lam thay doi du lieu server.
- `GET /api/v1/trips/{tripId}`: dung GET va `PathVariable` vi `tripId` dinh danh mot chuyen xe cu the.
- `GET /api/v1/trips?from=...&to=...`: dung query param vi `from` va `to` la dieu kien loc danh sach, khong phai ID tai nguyen.
- `POST /api/v1/trips/{tripId}/tickets`: dung POST vi dang tao mot tai nguyen moi la ve xe. Server co the tu sinh `ticketId`.
- `DELETE /api/v1/tickets/{ticketId}`: dung DELETE vi nghiep vu la huy/xoa ve theo dinh danh cu the.
- `PUT /api/v1/tickets/{ticketId}/passenger`: dung PUT vi cap nhat thong tin hanh khach tai mot URI cu the va co tinh idempotent.

Endpoint de phan van nhat la cap nhat hanh khach: co the dung `PATCH /api/v1/tickets/{ticketId}` neu chi cap nhat mot phan ticket. O day chon `PUT /api/v1/tickets/{ticketId}/passenger` vi yeu cau chi ro cap nhat tron bo nhom thong tin hanh khach gom ho ten va so dien thoai.
