# Usu-riorepository-
import java.util.List;

public interface UsuarioRepository {
    void salvar(Usuario usuario);
    Usuario buscarPorEmail(String email);
    List<Usuario> buscarTodos();
}
import java.util.ArrayList;
import java.util.List;

public class UsuarioRepositoryImpl implements UsuarioRepository {
    private List<Usuario> usuarios;

    public UsuarioRepositoryImpl() {
        this.usuarios = new ArrayList<>();
    }

    @Override
    public void salvar(Usuario usuario) {
        usuarios.add(usuario);
    }

    @Override
    public Usuario buscarPorEmail(String email) {
        for (Usuario usuario : usuarios) {
            if (usuario.getEmail().equals(email)) {
                return usuario;
            }
        }
        return null;
    }

    @Override
    public List<Usuario> buscarTodos() {
        return usuarios;
    }
}
