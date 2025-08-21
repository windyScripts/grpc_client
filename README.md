protoc --go_out=. --go-grpc_out=. proto/main.proto
go run client.go