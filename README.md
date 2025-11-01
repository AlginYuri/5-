import colorama
import inspect

print("Содержимое colorama:")
print(dir(colorama))

print("\nСодержимое Fore:")
print(dir(colorama.Fore))
print("\nФункции init и deinit:")
print(inspect.getdoc(colorama.init))
print(inspect.getdoc(colorama.deinit))
